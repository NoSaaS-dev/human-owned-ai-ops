# End-to-End Synthetic OpenHands Workflow

> **[SYNTHETIC EXAMPLE — Northstar Relay Ltd. — Baseline `2026-10-14` + Post-Baseline Follow-On Projection (`2026-10-19..20`)]**
> Shows how a six-person team uses **one self-hosted OpenHands server** across both operating environments — keeping commercial decisions in human-adjudicated sessions (`Part 1`, as of the `2026-10-14` repo baseline) and software delivery in SHA-bound automated stations (`Part 2`, projected follow-on week after `v1.8.0` ships).

---

## Scenario

During Q4 discovery calls, two fintech prospects ask whether **RelayForm** can export a tamper-evident JSON delivery receipt archive to S3-compatible object storage — and whether Northstar offers a fixed-fee readiness assessment around it.

This single customer signal touches **both** sides of the architecture:

1. **Business question (No Compiler — `2026-10-14` repo baseline)**: Should we pilot a fixed-price `$4,000` *Technical Webhook Evidence Readiness Assessment* (`DEC-2026-005`, `Critical` tier across 3 clients = `45.0h` aggregate)? On `2026-10-14`, both controllers issue `CHALLENGE` in separate fresh sessions and Strategist commits revised Draft v2 (`Challenged`, awaiting Elena's human decision).
2. **Engineering task (Has a Compiler — `2026-10-19..20` post-baseline projection)**: Once Elena approves the pilot and `v1.8.0` (`PR #184`) ships on `2026-10-16`, Marcus opens `Issue #194` (`PR #195`) for deterministic S3/MinIO batch receipt archiving toward `v1.8.1`.

```mermaid
sequenceDiagram
    actor Founder as Elena / Marcus (Humans)
    participant Canvas as OpenHands Agent Canvas<br/>(Fresh Business Sessions)
    participant OpsGit as Private Ops Repo<br/>(business/)
    participant Auto as OpenHands Automations<br/>(Isolated Station Containers)
    participant CodeGit as GitHub: relayform<br/>(Code + CI)

    Founder->>Canvas: 2026-10-14 Session 1 (Strategist): Draft DEC-2026-005 (Critical, 3 clients)
    Canvas->>OpsGit: Commits Draft v1 on branch proposal/dec-2026-005
    Founder->>Canvas: 2026-10-14 Session 2 (Finance Auditor) & Session 3 (Devil's Advocate)
    Canvas->>OpsGit: Separate fresh audits -> CHALLENGE (15.0h+$50=$1,550 -> 60.66%, $0 Setup discount, non-CPA clause)
    Canvas->>OpsGit: Strategist commits revised Draft v2 (Status on 2026-10-14: Challenged, awaiting Elena)

    Note over Founder,CodeGit: Post-Baseline Projection (Week of 2026-10-19, after Elena approves & v1.8.0 ships)
    Founder->>CodeGit: Marcus opens Issue #194 & confirms ready-for-dev after 01-triage check
    Auto->>CodeGit: 02-developer (ns-dev-bot) pushes PR #195 (sha_1 = 4e81a20...1a11)
    par Concurrent Verification on sha_1
        Auto->>CodeGit: 03-reviewer (ns-review-bot, no untrusted test exec) -> REQUEST_CHANGES
        CodeGit->>CodeGit: GitHub Actions CI passes 363 tests on merge-ref for sha_1
    end
    Auto->>Auto: 04-watchdog (No-LLM script) CAS lease -> retry 0->1 -> dispatches 02-developer
    Auto->>CodeGit: 02-developer pushes idempotent key fix (sha_2 = 91b7c04...2b64)
    par Concurrent Re-Verification on sha_2
        Auto->>CodeGit: 03-reviewer verifies fix -> APPROVE (Reviewed-SHA: 91b7c04...2b64)
        CodeGit->>CodeGit: GitHub Actions CI green on sha_2 (364 tests run)
    end
    Auto->>CodeGit: 04-watchdog re-fetches head/base -> promotes sha_2 to preview-ready
    Founder->>CodeGit: Marcus verifies preview archive & tags release v1.8.1
```

---

## Part 1: Business Decision in Agent Canvas (`2026-10-14` Baseline — 3 Fresh Sessions)

1. **Session 1 — Strategist Proposal**:
   - Elena opens an interactive conversation in self-hosted OpenHands Agent Canvas (`ops-management` profile) attached to `northstar-relay/ops-hq`.
   - OpenHands auto-loads `AGENTS.md`. Elena pastes the Strategist prompt from [../../business/roles/strategist/CHARTER.md](../../business/roles/strategist/CHARTER.md).
   - The agent reads `INDEX.md`, `SNAPSHOT.md`, `OBJECTIVES.md`, `strategist/STATE.md`, `decisions/README.md`, `decisions/TEMPLATE.md`, and `finance/README.md` (skipping `development/`, `comms/`, and other role states).
   - In Northstar Relay's synthetic private operational repo, it commits Draft v1 of `DEC-2026-005` on branch `proposal/dec-2026-005` *(note: `DEC-2026-005` is a synthetic unbundled decision record summarized in this starter in [../../business/decisions/README.md](../../business/decisions/README.md) and [../../examples/business-decision.md](../../examples/business-decision.md), rather than a separate file under `business/decisions/`)*.

2. **Session 2 & Session 3 — Separate Fresh Controller Challenges**:
   - Elena opens **two separate fresh conversations** against the **same committed Draft v1 SHA** so neither controller sees the Strategist chat or the other controller's draft output:
     - **Session 2 (`Finance Auditor`)** issues `CHALLENGE`: Escalates tier from `Material` to `Critical` (`3 * 15.0h = 45.0h > 25.0h` aggregate threshold); requires `12.0h` build/close + `3.0h` (`25%`) handover reserve + `$50/client` worst-case tooling cap = **`$1,550.00` cost on `$3,940.00` net (`60.66%` standalone direct margin)**; and **removes a proposed `$500` follow-on Setup discount** (which would drop Setup standalone margin to `59.39% < 60.0%`).
     - **Session 3 (`Devil's Advocate`)** issues `CHALLENGE`: Requires renaming *"SOC 2 Audit"* to *"Technical Webhook Evidence Readiness Assessment"*, adding a mandatory SOW clause stating Northstar is not a CPA firm and provides zero formal SOC 2 attestation (`comms/README.md`), and capping concurrency at `1 assessment/week`.

3. **Single Consolidated Revision (`Status: Challenged` on `2026-10-14`)**:
   - Strategist incorporates all required tightens in a single Draft v2 pass (`<= 1` challenge round). At the close of `2026-10-14` (the committed repository baseline in `SNAPSHOT.md`, `decisions/README.md`, and [../../examples/business-decision.md](../../examples/business-decision.md)), `DEC-2026-005` sits in `Challenged` awaiting Elena's final human sign-off.

---

## Part 2: Post-Baseline Feature Delivery via OpenHands Automations (`2026-10-19..20` Projection)

*(Illustrative follow-on projection after Elena approves `DEC-2026-005` on `2026-10-15` and `RelayForm v1.8.0` tags on `2026-10-16`.)*

1. **Issue Intake & Trusted Maintainer Gate (`01-triage`)**:
   - Marcus opens `northstar-relay/relayform#194` describing S3-compatible JSONL batch receipt export with SHA-256 manifest files.
   - `01-triage` (`factory-triage` profile, read-only repo token) inspects `pkg/storage/` and `pkg/receipts/`, posts four numbered acceptance criteria (`AC-1`..`AC-4`), and applies `triage-proposed-ready`. Marcus (human maintainer with verified repository `admin` permission) applies `ready-for-dev`.

2. **Initial Implementation (`02-developer`, `sha_1 = 4e81a20c9b3d17f5e6208a41c3d9f07b28e51a11`)**:
   - Deterministic preflight verifies isolated Docker sandbox mode, `factory-developer` secret scoping (`GITHUB_DEV_BOT_PAT` only), Marcus's maintainer permission on `ready-for-dev`, and an atomic CAS claim lease on `issue:194`.
   - `ns-dev-bot` writes 6 integration tests covering `AC-1`..`AC-4`, implements `pkg/receipts/s3_exporter.go`, and opens `PR #195` (`Closes #194`) at `4e81a20c9b3d17f5e6208a41c3d9f07b28e51a11` (`4e81a20`).

3. **Concurrent Verification & Single Bounded Retry**:
   - GitHub Actions CI passes all 363 executed tests (`lint`, `unit-tests`, `integration-tests`, `migration-check`) and emits the CI manifest tying `pr_head_sha = 4e81a20...1a11` and `pr_base_sha` to `tested_commit_sha`.
   - Concurrently, `03-reviewer` (`factory-reviewer` profile under distinct `ns-review-bot` account, inspecting the diff and CI logs **without** executing untrusted PR binaries inside the PAT-bearing container) catches a partial-upload edge case: if upload fails after writing `.jsonl.gz` but before writing `.manifest.sha256`, the next batch leaves an orphaned partial object. It submits `REQUEST_CHANGES` (`Reviewed-SHA: 4e81a20c9b3d17f5e6208a41c3d9f07b28e51a11`).
   - Five minutes later, `04-watchdog` (no-LLM Python script) acquires a CAS transition lease, sees `retry_count == 0 < 2`, dispatches `02-developer` once (`retry_count = 1`), and records `dispatch_run_id`.

4. **Remediation, Fresh 40-Char SHA Approval, and Preview Promotion (`sha_2 = 91b7c04d6a2e83c1b4509f72e1a6c83d49f02b64`)**:
   - `02-developer` switches to deterministic content-addressed keys (`date/hour/batch-<manifest-hash>.jsonl.gz`), adds a partial-failure retry test (364 total tests), and pushes `91b7c04d6a2e83c1b4509f72e1a6c83d49f02b64` (`91b7c04`).
   - GitHub dismisses prior review state; CI passes 364 non-zero tests across all required suites on `91b7c04...2b64`; and a fresh `03-reviewer` container submits `APPROVE` (`Reviewed-SHA: 91b7c04d6a2e83c1b4509f72e1a6c83d49f02b64`).
   - On its next tick, `04-watchdog` re-fetches `PR #195` to verify `head.sha` and `base.sha` have not moved, deploys `preview_sha = 91b7c04...2b64`, applies `preview-ready`, and logs `$4.85` total LLM spend (`$0.00` for Watchdog).

5. **Human Acceptance & Release**:
   - Marcus verifies the preview MinIO manifest in three minutes, merges `PR #195`, and cuts human-signed release tag `v1.8.1`.

---

## Portability Takeaway

If Northstar Relay switched tomorrow from OpenHands to a different agent CLI or replaced every underlying LLM provider:

- Zero files in `business/` or `development/` would need to be rewritten.
- Every Decision Card, outcome review, role charter, and engineering contract invariant would remain intact in Git.
- Only the thin profile and trigger definitions in `integrations/` would change.
