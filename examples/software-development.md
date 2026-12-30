# Example 3 — Delivering a Software Feature

> **[SYNTHETIC EXAMPLE — Northstar Relay Ltd. — Baseline `2026-10-14` (`PR #184` in `preview-ready`) + Simulated Release & 30-Day Check]**
> Shows how a product engineering task (`Issue #183` -> `PR #184`) moves through the automated software pipeline (`Issue -> Triage -> Maintainer Gate -> Developer -> Independent Reviewer + CI -> Watchdog -> Preview -> Human Release`) under [../development/CONTRACT.md](../development/CONTRACT.md).

---

## 1. Initial Request (`2026-10-13`)

To satisfy Q4 `OBJECTIVES.md` `KR2.1`, Marcus Chen opens GitHub issue `northstar-relay/relayform#183` *(note: GitHub issues and pull requests share a single repository sequence, so `Issue #183` produces `PR #184`)*:

> **Title**: Add batch dead-letter queue (DLQ) replay preserving original inbound HMAC headers
> **Summary**: Operators currently replay dead-lettered events one by one via `relayform dlq retry <id>`. We need `relayform dlq replay --route <name> --since <iso8601> --limit <N>` (and matching admin API `POST /v1/dlq/replay`) that replays failed events while preserving the exact original inbound payload bytes and raw signature/timestamp header lines, plus adding `X-RelayForm-Replay-Count` and a deterministic `Idempotency-Key`.

---

## 2. Selected Role or Station

Software delivery pipeline stations (each running in an isolated Docker container with verified per-profile secret scoping and separated GitHub user accounts):

1. **[01 — Triage](../development/stations/01-triage.md)** (`ns-triage-bot`, `factory-triage` profile)
2. **Trusted Maintainer Gate**: Marcus Chen (human maintainer with verified repository `admin` permission) applies `ready-for-dev` after `01-triage` posts `triage-proposed-ready`
3. **[02 — Developer](../development/stations/02-developer.md)** (`ns-dev-bot`, `factory-developer` profile)
4. **[03 — Independent Reviewer](../development/stations/03-reviewer.md)** (`ns-review-bot`, `factory-reviewer` profile — diff & CI artifact inspection without running untrusted PR binaries with PAT present) + **GitHub Actions CI** (concurrent)
5. **[04 — Watchdog](../development/stations/04-watchdog.md)** (deterministic Python script — zero LLM tokens)
6. **Human Release Owner**: Marcus Chen / Elena Vance

---

## 3. Files Loaded

- **01 — Triage**: `AGENTS.md`, `development/CONTRACT.md`, `relayform` repo `AGENTS.md`, `internal/dlq/README.md`, and read-only inspection of `internal/dlq/store.go`, `internal/delivery/signer.go`, and `migrations/`.
- **02 — Developer**: `AGENTS.md`, `development/CONTRACT.md`, `relayform` repo `AGENTS.md`, Triage Acceptance Criteria comment on `Issue #183`, `internal/dlq/*`, `internal/delivery/*`, `cmd/relayform/dlq.go`, and `migrations/017_dlq_table.sql`.
- **03 — Independent Reviewer**: `AGENTS.md`, `development/CONTRACT.md`, `relayform` repo `AGENTS.md`, `Issue #183` + Triage AC checklist, CI test manifest, and `git diff main..pr_head_sha` + touched source/test files.

---

## 4. Information Intentionally Excluded

- **All `business/` files** (`SNAPSHOT.md`, financial ledgers, client names, marketing plans): Coding agents never load commercial company financials into engineering sandboxes.
- **Unrelated `relayform` subsystems** (`internal/ui/`, `internal/metrics/prometheus.go`): Progressive loading stopped at `internal/dlq/` and `internal/delivery/`.
- **`02-developer` container & chat transcript**: Completely inaccessible to `03-reviewer` (separate container workspace, separate GitHub user account).

---

## 5. Proposed Output (Triage Spec on `Issue #183` & Developer `PR #184`)

### Step A: Triage Output (`01-triage`) & Maintainer Authorization
`ns-triage-bot` verifies affected paths exist, checks PostgreSQL migration rules, and posts numbered Acceptance Criteria; Marcus Chen confirms `ready-for-dev`:

- **`AC-1`**: Replay processes up to `--limit` (`1..1000`, default `100`) dead-lettered events matching `--route` and `failed_at >= --since` in chronological order.
- **`AC-2`**: Outbound replay request sends **byte-for-byte identical raw body** and preserves all original inbound header lines (including multiple `X-Webhook-Signature` header entries during dual-key rotation) without re-signing or JSON re-serializing payload bytes.
- **`AC-3`**: Prevents concurrent double-claim and handles mid-flight worker crashes cleanly using a **two-phase claim lease** (`replay_claimed_at` + `replay_lease_until` claimed via `FOR UPDATE SKIP LOCKED` in transaction 1, followed by outbound HTTP delivery carrying deterministic `Idempotency-Key: dlq-<event_id>-replay-<attempt>`, followed by finalizing `replay_count = <attempt>` and status in transaction 2 — since external HTTP calls cannot be rolled back inside a PostgreSQL transaction).
- **`AC-4`**: Includes reversible additive index migration (`up_018.sql` / `down_018.sql`) creating and dropping `idx_dlq_route_failed_at` with `CREATE INDEX CONCURRENTLY` / `DROP INDEX CONCURRENTLY` marked `-- relayform:no-transaction` (because PostgreSQL forbids `CONCURRENTLY` inside a transaction block), verified by CI's `migration-check` including invalid-index cleanup check.

### Step B: Initial Developer PR (`02-developer`, `sha_1 = 62c0d19e4b8a13f7c5209d84e1b3a6f07c29d412`)
`ns-dev-bot` acquires the CAS claim lease for `issue:183`, pushes branch `factory/issue-183-dlq-batch-replay`, and opens non-draft **`PR #184`** (`Closes #183`) at `62c0d19e4b8a13f7c5209d84e1b3a6f07c29d412` (`62c0d19`) containing the implementation, non-transactional `018` migration files, AC Traceability Table, and 7 new tests (`305 -> 312` unit tests, `43 -> 47` integration tests).

---

## 6. Review, Bounded Retry, and Watchdog Promotion (`2026-10-13..2026-10-14`)

### Pass 1 on `sha_1 = 62c0d19e4b8a13f7c5209d84e1b3a6f07c29d412` (Concurrent CI + Independent Review)
- **CI Verification**: All 4 required suites (`lint`, `unit-tests`, `integration-tests`, `migration-check`) pass on the GitHub Actions merge-ref for `62c0d19...d412` against `pr_base_sha`, recording `312` unit and `47` integration tests executed (`> 0` per suite).
- **03 — Independent Reviewer (`ns-review-bot`)**: Submits **`REQUEST_CHANGES`** (`Reviewed-SHA: 62c0d19e4b8a13f7c5209d84e1b3a6f07c29d412`), catching an `AC-2` multi-header defect that unit tests missed:
  > *"`internal/dlq/replay.go:88` decodes stored `raw_headers` JSON into `map[string]string` and calls `req.Header.Set(k, v)`. When an upstream sender transmits multiple `X-Webhook-Signature` header lines (or case-distinct entries before canonicalization) during dual-secret rotation, decoding into `map[string]string` overwrites all but the last value. Store ordered `[]HeaderPair` (or `map[string][]string` replayed via `req.Header.Add`) and add a multi-header regression test."*
- **04 — Watchdog (`*/5 * * * *` deterministic script)**: Evaluates Section 6 Step 8 on `62c0d19...d412`, acquires an atomic CAS lease with deterministic `idempotency_key`, increments `retry_count` (`0 -> 1`), dispatches `02-developer` once, and finalizes `dispatch_run_id`.

### Pass 2 on `sha_2 = a94f21c8e3d04b72f5196c38a104e7d29b53c610` (`2026-10-14` Baseline State)
- **02 — Developer**: Switches raw header persistence/replay to ordered `[]HeaderPair` applied via `req.Header.Add`, adds `TestBatchReplayPreservesMultipleSignatureHeaderLines` (`48` integration tests total), replies to the review thread with commit `a94f21c8e3d04b72f5196c38a104e7d29b53c610`, and pushes.
- **GitHub Branch Protection**: Automatically dismisses prior review state on new push.
- **CI Verification**: Green on `a94f21c...c610` (`312` unit + `48` integration + non-transactional `018` `CONCURRENTLY` up/down check).
- **03 — Independent Reviewer**: Fresh container inspects `a94f21c...c610`, verifies the new multi-header test fails under `map[string]string`, resolves the thread, and submits **`APPROVE`** (`Reviewed-SHA: a94f21c8e3d04b72f5196c38a104e7d29b53c610`).
- **04 — Watchdog**: Acquires CAS promotion lease, re-fetches live `PR #184` to confirm `head.sha` and `base.sha` match the CI manifest, deploys `preview_sha = a94f21c8e3d04b72f5196c38a104e7d29b53c610` to `https://preview-pr-184.internal.example`, and applies `preview-ready` (matching [../cockpit/example-dashboard.md](../cockpit/example-dashboard.md) on `2026-10-14`).

---

## 7. Simulated Human Release & Persistent Updates (`2026-10-16` Post-Baseline Projection)

- Marcus runs a 1,000-event synthetic replay burst against preview, confirms non-transactional `down_018.sql` (`DROP INDEX CONCURRENTLY`) completes in `< 2 seconds` without blocking concurrent writes, merges `PR #184` passing `expected_head_sha = a94f21c8e3d04b72f5196c38a104e7d29b53c610`, and signs production release tag `v1.8.0`.
- Operator documentation (`docs/cli/dlq-replay.md`) ships inside `PR #184`, and `production-director/STATE.md` + `relations-director/STATE.md` close out `KR2.1`.

---

## 8. Simulated 30-Day Post-Release Evaluation (`2026-11-15` Projection)

- **Simulated technical outcome**: `v1.8.0` adopted across all 11 retainer clients and `~140` community deployments with **0 regressions** and **0 data-loss bugs** (`KR2.3`). The multi-header signature defect caught by `03-reviewer` prevented signature-verification failures during secret rotation.
- **Pipeline economics**: Total LLM cost for `Issue #183` / `PR #184` across 1 Triage + 2 Developer + 2 Reviewer runs was **`$5.40`**; Watchdog cost **`$0.00`**.
