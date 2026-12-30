# Station 04 — Watchdog (Deterministic Orchestration)

> **Reference specification**: Watchdog is **pure deterministic orchestration code — never an LLM prompt**. It evaluates exact boolean invariants over GitHub, CI, and retry state to advance verified pull requests to Preview, dispatch bounded Developer retries, or escalate to human engineers.

## 1. Purpose

Act as the deterministic state-machine gatekeeper between concurrent verification (**03 Independent Reviewer** + **CI Verification**) and downstream delivery (**Preview** -> **Human Production Release**).

Running Watchdog as deterministic code provides two operational properties:

1. **Exact predicate evaluation**: Revision equality (`head`, `base`, `tested`, `preview`), required check names, per-suite non-zero test counts, human review objections, and retry limits follow explicit boolean rules.
2. **Zero idle LLM token cost**: Polling open PRs every five minutes costs `$0.00` in model inference.

## 2. Trigger

- **Cron schedule (recommended even when webhooks exist)**: Runs every 5 minutes (`*/5 * * * *`) to reconcile all open factory pull requests (`head.ref` matching `factory/issue-*`), catching missed webhooks or timed-out runs.
- **Optional event fast-path**: `pull_request_review.submitted` and `check_suite.completed`.

## 3. Inputs and Outputs

### Inputs (API & Compare-and-Swap State Only — No Markdown Context Window)

- Open pull requests matching `branch_prefix = "factory/issue-"`
- PR metadata: `pr.number`, `pr.draft`, `pr.mergeable_state`, `pr.user.login`, `pr.head.repo.full_name`, `pr.base.repo.full_name`, `pr.head.sha`, `pr.base.sha`, `head_pushed_at`
- Pull request reviews from GitHub API (`author`, `author_association`, `state`, `commit_id`, `body`, `submitted_at`)
- Latest CI check runs for `pr.head.sha` (`app.slug`, `name`, `status`, `conclusion`, plus structured CI test manifest recording `(pr_head_sha, pr_base_sha, tested_commit_sha, suite_name, tests_executed)`)
- Deployed preview metadata (`preview_sha`, `head_sha`, `base_sha`, `source_tested_sha`) confirming the live preview artifact was built from `ci_manifest.tested_commit_sha`
- Atomic compare-and-swap (CAS) state record keyed by `(repo, pr.number)`:
  - `retry_count` (`int`, `0..MAX_RETRIES`, max `2` automated remediations after initial attempt)
  - `dispatched_sha` (`40-char SHA | None`), `dispatch_run_id` (`str | None`), and `dispatched_at` (`unix_ts | None`)
  - `promoted_head_sha` (`40-char SHA | None`), `promoted_base_sha` (`40-char SHA | None`), `promoted_tested_sha` (`40-char SHA | None`), and `preview_sha` (`40-char SHA | None`)
  - `pending_op` (`"retry" | "promote" | None`), `pending_key` (`str | None` deterministic idempotency key), `lease_owner` (`str | None`), and `lease_expires_at` (`unix_ts`)

> **Concurrency vs external side-effect crash boundary**: A CAS lease prevents two overlapping Watchdog polls from claiming a transition concurrently, **not** duplicate external side effects if Watchdog loses an HTTP response or crashes after calling the runner/preview API and before `finalize_cas_state`. Watchdog therefore attaches a deterministic `pending_key` before every external call: if an expired unfinalized `pending_op` can be confirmed via read-only lookup by `pending_key`, Watchdog reconciles state once; **if external completion is unknown, Watchdog fails closed immediately to `needs-human` (`ESCALATE_AMBIGUOUS_SIDE_EFFECT`) with zero automatic re-execution and zero unbounded recovery loops**.

### Outputs

Exactly **one** deterministic state transition per PR per evaluation:

- **Wait (no-op)**: CI still running or Independent Review not yet posted for `pr.head.sha`
- **Dispatch Bounded Remediation**: Triggers `02-developer` once for `pr.head.sha` and increments `retry_count` (when `retry_count < MAX_RETRIES`)
- **Escalate to Human (`needs-human`)**: Halts automation when `retry_count >= MAX_RETRIES` or an unrecoverable policy violation occurs
- **Promote to Preview**: Triggers preview deployment (or merges to staging/integration branch under branch protection) and applies `preview-ready`, queuing human product acceptance and production release

## 4. Allowed and Forbidden Actions

| Allowed Actions | Forbidden Actions |
|---|---|
| Query GitHub PRs, reviews, check runs, and Watchdog KV state | Invoke an LLM to interpret whether failing tests or review comments "mostly pass" |
| Dispatch `02-developer` with structured failure payload when `retry_count < MAX_RETRIES` | Promote or merge any PR lacking `review.commit_id == pr.head.sha` from the Reviewer identity |
| Apply status labels (`retrying`, `preview-ready`, `needs-human`) and post concise transition receipts | Promote or merge when any required CI check is missing, skipped, or reports `0` executed tests |
| Trigger staging/preview deployment or integration merge once all SHA invariants pass | Cut production release tags or deploy directly to production infrastructure |

## 5. Six Mandatory Preconditions Before Preview Promotion (or `NOOP_ALREADY_PROMOTED`)

Every one of the following six preconditions must evaluate true on the **exact current `(SHA = pr.head.sha, BASE = pr.base.sha)`** — both before initial promotion and on every subsequent poll before Watchdog may return `NOOP_ALREADY_PROMOTED`:

1. **Non-draft & clean mergeability**: `not pr.draft` and `pr.mergeable_state == "clean"` (`"unknown"` waits within timeout; `"dirty"`, `"blocked"`, or `"behind"` never burn code-fix retries).
2. **Trusted same-repo factory provenance**: `pr.head.repo.full_name == pr.base.repo.full_name` and `pr.user.login == DEVELOPER_BOT_LOGIN` (`DEVELOPER_BOT_LOGIN != REVIEWER_BOT_LOGIN`).
3. **Fresh independent bot approval on `SHA`**: Latest review from `REVIEWER_BOT_LOGIN` has `review.state == "APPROVED"`, `review.commit_id == SHA`, and `"Reviewed-SHA: " + SHA` (full 40-char SHA) in `review.body`.
4. **Zero human review objections**: No unresolved `CHANGES_REQUESTED` review from any human maintainer exists on the PR (even if submitted after an earlier preview deployment on the same `SHA`).
5. **All required CI checks green + confirmed `head`/`base`/`tested` binding**: Every job in `REQUIRED_CI_CHECKS` (`lint`, `unit-tests`, `integration-tests`, `migration-check`) succeeded on the **latest check suite** for `SHA` from the trusted CI app (`app.slug == "github-actions"`), and the CI manifest confirms `ci_manifest.pr_head_sha == SHA`, `ci_manifest.pr_base_sha == BASE`, and non-empty `ci_manifest.tested_commit_sha` (accounting for GitHub Actions `refs/pull/<N>/merge` evaluation). For an already-promoted PR, the deployed preview artifact must also confirm `source_tested_sha == ci_manifest.tested_commit_sha` and `preview_sha == state.preview_sha`.
6. **Per-suite non-empty tests & protected workflow rule**: Every test suite in `REQUIRED_CI_CHECKS` reports `tests_executed > 0` (`>= suite_min_expected`), and if `.github/workflows/` or protected CI/linter configs changed, **both** human-applied `allow-ci-edit` **and** a fresh `APPROVED` review on `SHA` from a **human maintainer** are present.

## 6. Deterministic State-Transition Table

Watchdog evaluates rules **top to bottom** (`SHA = pr.head.sha`, `BASE = pr.base.sha`). Any change in `head`, **any change in `base` alone**, any new human `CHANGES_REQUESTED`, any red/pending CI check, or any broken tested-to-deployed artifact binding revokes `preview-ready` immediately; `NOOP_ALREADY_PROMOTED` occurs **only at Step 11 after full verification**:

| Order | Condition on Current Poll (`SHA = pr.head.sha`, `BASE = pr.base.sha`) | Transition & Side Effect |
|---:|---|---|
| **1** | `pr.head.repo != pr.base.repo` **or** `pr.user.login != DEVELOPER_BOT_LOGIN` | **`HALT_UNTRUSTED_ORIGIN`** — Strip `preview-ready` if present, apply `needs-human`, `0` retries burned. |
| **2** | `pr.draft` **or** `"needs-human" in pr.labels` | **`NOOP_INACTIVE`** — Strip stale `preview-ready` if present; wait for human or draft completion. |
| **3** | `state.pending_op is not None` (in-flight or crashed unfinalized external call) | - If `lease_expires_at >= now`: **`WAIT_CONCURRENT_LEASE`**.<br/>- Else if read-only lookup by `state.pending_key` confirms exact remote run/preview artifact: finalize state once and continue evaluation.<br/>- Else (lost response / crash before finalize with unknown remote state): clear `pending_op`, strip `preview-ready`, apply `needs-human` (**`ESCALATE_AMBIGUOUS_SIDE_EFFECT`** — zero automatic retry). |
| **4** | Protected CI/workflow paths modified without **both** `allow-ci-edit` label **and** fresh human maintainer `APPROVED` review on `SHA` | **`ESCALATE_PROTECTED_PATH`** — Revoke any `preview-ready`, apply `needs-human` (`0` retries burned). |
| **5** | Unresolved `CHANGES_REQUESTED` from any human maintainer | **`BLOCK_ON_HUMAN_REVIEW`** — Revoke any `preview-ready` (even if `SHA` is unchanged); block automated progression. |
| **6** | *Readiness & Stale-Preview Revocation Gate* (evaluated before steps 7–12) | Compute `ci_status` (verifying `pr_head_sha == SHA`, `pr_base_sha == BASE`, `tested_commit_sha`, and `tests_executed > 0`), `review_status` on `SHA`, and `artifact_bound` (`promoted_head_sha == SHA`, `promoted_base_sha == BASE`, `promoted_tested_sha == ci_manifest.tested_commit_sha`, and live preview matches `preview_sha` & `promoted_tested_sha`). If `"preview-ready" in pr.labels` or `promoted_head_sha` is set and **any** readiness invariant or `mergeable_state == "clean"` fails, **remove `preview-ready` and clear `promoted_*` / `preview_sha` immediately** before continuing to Step 7. |
| **7** | `pr.mergeable_state == "dirty"` **or** `"unknown"` | - `"dirty"` (merge conflict): **`ESCALATE_CONFLICT`** (`needs-human`, `0` retries burned).<br/>- `"unknown"`: **`WAIT_MERGEABLE`** if `now - head_pushed_at <= MAX_WAIT_SECONDS` (`3600s`), else **`ESCALATE_TIMEOUT`** (`needs-human`). |
| **8** | (`ci_status == "FAILED"` **or** `review_status == "CHANGES_REQUESTED"`) **and** `pr.mergeable_state not in ("blocked", "behind")` *(sole conditions allowed to consume retries; keeps `"unstable"` eligible for CI fixes)* | - If `state.dispatched_sha == SHA` and `state.dispatch_run_id` is set: query runner status; if runner finished (`COMPLETED`/`FAILED`/`STOPPED`) without moving `SHA` **or** `now - state.dispatched_at > MAX_REMEDIATION_SECONDS` (`1800s`), apply `needs-human` (**`ESCALATE_STALLED_REMEDIATION`**); else **`WAIT_FOR_NEW_COMMIT`**.<br/>- Else if `state.retry_count >= MAX_RETRIES` (`2`): apply `needs-human` (**`ESCALATE_RETRY_CAP`**).<br/>- Else: acquire CAS lease -> persist `pending_op="retry"`, `pending_key`, `dispatched_sha=SHA`, `dispatched_at=now`, `retry_count += 1` -> dispatch `02-developer` with `pending_key` -> finalize `dispatch_run_id`, clear `pending_op` (**`DISPATCH_RETRY`**). |
| **9** | `ci_status == "PENDING"` **or** `review_status == "PENDING"` | **`WAIT_PENDING`** if `now - head_pushed_at <= MAX_WAIT_SECONDS`, else **`ESCALATE_TIMEOUT`** (`needs-human`). |
| **10** | `pr.mergeable_state != "clean"` (e.g., `"blocked"`, `"behind"`, or `"unstable"` without retryable failure) | **`ESCALATE_MERGE_BLOCKED`** — Apply `needs-human` (`0` retries burned). *(Defensive guard before Steps 11–12: if `ci_status != "PASSED"`, `review_status != "APPROVED"`, or `not tested_sha`, fail closed to `needs-human` — **`ESCALATE_UNVERIFIED_CHECK`** — so unknown check results never promote by fallthrough.)* |
| **11** | Explicit `ci_status == "PASSED"`, `review_status == "APPROVED"`, non-empty `tested_sha` (all 6 preconditions hold) **and** `artifact_bound` is `True` | - If `"preview-ready" not in pr.labels` *(prior poll crashed after `finalize_cas_state` before adding label)*: add `preview-ready` without re-deploying (**`RECONCILE_PREVIEW_LABEL`**).<br/>- Else: **`NOOP_ALREADY_PROMOTED`** (verified healthy readiness). |
| **12** | Explicit `ci_status == "PASSED"`, `review_status == "APPROVED"`, non-empty `tested_sha` (all 6 preconditions hold) **and** `not artifact_bound` | Acquire CAS lease -> persist `pending_op="promote"`, `pending_key` -> **re-fetch live PR**; if `live.head_sha != SHA` or `live.base_sha != BASE`, clear `pending_op`, release lease (**`ABORT_STALE_HEAD_OR_BASE`**) -> deploy preview passing `(expected_head_sha=SHA, expected_base_sha=BASE, source_tested_sha=ci_manifest.tested_commit_sha, idempotency_key=pending_key)` -> verify returned artifact `source_tested_sha` -> finalize `promoted_head_sha`, `promoted_base_sha`, `promoted_tested_sha`, `preview_sha`, clear `pending_op` -> apply `preview-ready` (**`PROMOTE_TO_PREVIEW`**). |

## 7. Handoff Rules

- **On `DISPATCH_RETRY`**: Triggered **only** on explicit `ci_status == "FAILED"` or bot `CHANGES_REQUESTED` when `pr.mergeable_state not in ("blocked", "behind")` (preserving automated CI remediation for `"unstable"` PRs while routing `"blocked"` and `"behind"` PRs to `WAIT_PENDING` or `ESCALATE_MERGE_BLOCKED` with zero retries burned). Sends `(pr_number, head_sha, failing_checks, review_comments, idempotency_key)` to [02 — Developer](02-developer.md); enforces `MAX_REMEDIATION_SECONDS` (`1800s`) and detects completed runners that failed to push a new commit (`ESCALATE_STALLED_REMEDIATION`).
- **On `ESCALATE_*`**: Fails closed (`needs-human`) on retry cap, timeouts, merge conflicts or `blocked`/`behind` states, unverified check/tested-SHA states, protected workflow edits, untrusted origins, stalled remediations, or ambiguous post-crash external side effects, surfacing the exact rule in [Cockpit TODAY & ENGINEERING views](../../cockpit/README.md).
- **On `PROMOTE_TO_PREVIEW` / `RECONCILE_PREVIEW_LABEL`**: Requires explicit `PASSED`, `APPROVED`, and non-empty `tested_sha`, binds `(promoted_head_sha, promoted_base_sha, promoted_tested_sha, preview_sha)` atomically, posts preview verification evidence and rollback plan, and waits for **Human Product Acceptance & Production Release** (Watchdog never deploys to production).

## 8. Non-Executable Deterministic Reference Pseudocode

```python
# Reference logic only (non-executable pseudocode matching Section 6 steps 1..12 verbatim)
MAX_RETRIES = 2                  # 1 initial PR attempt + at most 2 automated remediation retries
MAX_WAIT_SECONDS = 3600          # Finite deadline for pending CI, review, or unknown mergeability
MAX_REMEDIATION_SECONDS = 1800   # Finite deadline for dispatched 02-developer run to push a new SHA
REQUIRED_CI_CHECKS = ("lint", "unit-tests", "integration-tests", "migration-check")


def revoke_preview_readiness(pr, state):
    if "preview-ready" in pr.labels:
        remove_label(pr, "preview-ready")
    if state.promoted_head_sha is not None or state.preview_sha is not None:
        state = update_cas_state(
            state,
            promoted_head_sha=None,
            promoted_base_sha=None,
            promoted_tested_sha=None,
            preview_sha=None,
        )
    return state


def evaluate_pull_request(pr, reviews, check_runs, ci_manifest, live_preview, now_ts):
    state = load_cas_state(pr.repo, pr.number)
    sha, base_sha = pr.head_sha, pr.base_sha

    # 1. Enforce trusted same-repo factory provenance
    if pr.head_repo != pr.base_repo or pr.author_login != DEVELOPER_BOT_LOGIN:
        revoke_preview_readiness(pr, state)
        escalate_to_human(pr, reason="Untrusted fork or non-factory PR author")
        return "HALT_UNTRUSTED_ORIGIN"

    # 2. Inactive draft or human-halted PRs
    if pr.draft or "needs-human" in pr.labels:
        revoke_preview_readiness(pr, state)
        return "NOOP_INACTIVE"

    # 3. Check in-flight CAS lease or crashed unfinalized external side effect
    if state.pending_op is not None:
        if state.lease_expires_at >= now_ts:
            return "WAIT_CONCURRENT_LEASE"
        if state.pending_op == "retry":
            confirmed_run_id = lookup_run_by_idempotency_key(state.pending_key)
            if confirmed_run_id is not None:
                state = update_cas_state(
                    state, dispatch_run_id=confirmed_run_id, pending_op=None, pending_key=None
                )
            else:
                state = update_cas_state(state, pending_op=None, pending_key=None)
                revoke_preview_readiness(pr, state)
                escalate_to_human(pr, reason="Ambiguous retry dispatch outcome after crash/timeout")
                return "ESCALATE_AMBIGUOUS_SIDE_EFFECT"
        elif state.pending_op == "promote":
            art = lookup_preview_by_idempotency_key(state.pending_key)
            if (
                art is not None
                and ci_manifest is not None
                and art.head_sha == sha
                and art.base_sha == base_sha
                and art.source_tested_sha == ci_manifest.tested_commit_sha
            ):
                state = update_cas_state(
                    state,
                    promoted_head_sha=sha,
                    promoted_base_sha=base_sha,
                    promoted_tested_sha=art.source_tested_sha,
                    preview_sha=art.preview_sha,
                    pending_op=None,
                    pending_key=None,
                )
                live_preview = art
            else:
                state = update_cas_state(state, pending_op=None, pending_key=None)
                revoke_preview_readiness(pr, state)
                escalate_to_human(pr, reason="Ambiguous preview deploy outcome after crash/timeout")
                return "ESCALATE_AMBIGUOUS_SIDE_EFFECT"

    # 4. Protected CI/workflow paths require BOTH allow-ci-edit AND human approval on `sha`
    if touches_protected_ci_paths(pr.changed_files):
        if "allow-ci-edit" not in pr.labels or not has_fresh_human_approval(reviews, sha):
            revoke_preview_readiness(pr, state)
            escalate_to_human(pr, reason="Protected CI/workflow change lacks human approval on SHA")
            return "ESCALATE_PROTECTED_PATH"

    # 5. Any unresolved human CHANGES_REQUESTED revokes readiness & blocks progression
    if has_open_human_changes_requested(reviews):
        revoke_preview_readiness(pr, state)
        return "BLOCK_ON_HUMAN_REVIEW"

    # 6. Evaluate CI (head + base + tested_commit_sha + non-zero per-suite tests), bot review & artifact binding
    ci_status = verify_latest_trusted_checks(check_runs, ci_manifest, sha, base_sha, REQUIRED_CI_CHECKS)
    review_status = verify_independent_bot_review(reviews, sha, REVIEWER_BOT_LOGIN, pr.author_login)
    tested_sha = ci_manifest.tested_commit_sha if ci_manifest is not None else None
    artifact_bound = (
        ci_status == "PASSED"
        and bool(tested_sha)
        and state.promoted_head_sha == sha
        and state.promoted_base_sha == base_sha
        and state.promoted_tested_sha == tested_sha
        and state.preview_sha is not None
        and live_preview is not None
        and live_preview.preview_sha == state.preview_sha
        and live_preview.head_sha == sha
        and live_preview.base_sha == base_sha
        and live_preview.source_tested_sha == tested_sha
    )
    if not (
        pr.mergeable_state == "clean"
        and ci_status == "PASSED"
        and review_status == "APPROVED"
        and artifact_bound
    ):
        state = revoke_preview_readiness(pr, state)

    # 7. Dirty or unknown mergeability never consumes code-fix retries
    if pr.mergeable_state == "dirty":
        escalate_to_human(pr, reason="Merge conflict with base branch requires rebase review")
        return "ESCALATE_CONFLICT"
    if pr.mergeable_state == "unknown":
        if now_ts - pr.head_pushed_at > MAX_WAIT_SECONDS:
            escalate_to_human(pr, reason="Timed out waiting for GitHub mergeability computation")
            return "ESCALATE_TIMEOUT"
        return "WAIT_MERGEABLE"

    # 8. Retries execute ONLY on explicit CI failure or bot CHANGES_REQUESTED when not blocked/behind
    #    (keeps 'unstable' eligible for CI fixes while routing 'blocked'/'behind' to Step 9 or Step 10)
    if (
        ci_status == "FAILED" or review_status == "CHANGES_REQUESTED"
    ) and pr.mergeable_state not in ("blocked", "behind"):
        if state.dispatched_sha == sha and state.dispatch_run_id is not None:
            run_status = get_run_status(state.dispatch_run_id)
            if (
                run_status in ("COMPLETED", "FAILED", "STOPPED")
                or (state.dispatched_at is not None and now_ts - state.dispatched_at > MAX_REMEDIATION_SECONDS)
            ):
                escalate_to_human(pr, reason=f"Remediation stalled or exited without new commit at {sha[:7]}")
                return "ESCALATE_STALLED_REMEDIATION"
            return "WAIT_FOR_NEW_COMMIT"
        if state.retry_count >= MAX_RETRIES:
            escalate_to_human(pr, reason=f"Retry cap ({state.retry_count}/{MAX_RETRIES}) reached at {sha[:7]}")
            return "ESCALATE_RETRY_CAP"
        next_attempt = state.retry_count + 1
        idem_key = f"{pr.repo}:pr-{pr.number}:retry:{sha}:attempt-{next_attempt}"
        lease = try_acquire_cas_lease(
            state,
            pending_op="retry",
            pending_key=idem_key,
            dispatched_sha=sha,
            dispatched_at=now_ts,
            retry_count=next_attempt,
            ttl=300,
            now_ts=now_ts,
        )
        if not lease:
            return "WAIT_CONCURRENT_LEASE"
        run_id = dispatch_developer_remediation(pr, sha=sha, attempt=next_attempt, idempotency_key=idem_key)
        finalize_cas_state(lease, dispatch_run_id=run_id, pending_op=None, pending_key=None)
        return "DISPATCH_RETRY"

    # 9. Bounded wait on pending CI or pending Independent Review
    if ci_status == "PENDING" or review_status == "PENDING":
        if now_ts - pr.head_pushed_at > MAX_WAIT_SECONDS:
            escalate_to_human(pr, reason=f"Verification timed out (>{MAX_WAIT_SECONDS}s) at {sha[:7]}")
            return "ESCALATE_TIMEOUT"
        return "WAIT_PENDING"

    # 10. Any remaining non-clean mergeable_state (e.g., blocked, behind) escalates with 0 retries burned
    if pr.mergeable_state != "clean":
        escalate_to_human(pr, reason=f"PR mergeable_state is '{pr.mergeable_state}', not 'clean'")
        return "ESCALATE_MERGE_BLOCKED"

    # Defensive guard before Steps 11-12: require explicit PASSED, APPROVED, and non-empty tested_sha
    if ci_status != "PASSED" or review_status != "APPROVED" or not tested_sha:
        escalate_to_human(pr, reason="Unverified CI/review result or missing tested_commit_sha")
        return "ESCALATE_UNVERIFIED_CHECK"

    # 11. Verified readiness -> reconcile missing label after crash-before-label, or healthy NOOP
    if artifact_bound:
        if "preview-ready" not in pr.labels:
            add_label(pr, "preview-ready")
            return "RECONCILE_PREVIEW_LABEL"
        return "NOOP_ALREADY_PROMOTED"

    # 12. First promotion for verified (sha, base_sha, tested_sha)
    idem_key = f"{pr.repo}:pr-{pr.number}:promote:{sha}:{base_sha}:{tested_sha}"
    lease = try_acquire_cas_lease(
        state, pending_op="promote", pending_key=idem_key, ttl=300, now_ts=now_ts
    )
    if not lease:
        return "WAIT_CONCURRENT_LEASE"
    live_pr = refetch_pull_request(pr.repo, pr.number)
    if live_pr.head_sha != sha or live_pr.base_sha != base_sha:
        finalize_cas_state(lease, pending_op=None, pending_key=None)
        return "ABORT_STALE_HEAD_OR_BASE"
    art = deploy_preview_or_stage(
        live_pr,
        expected_head_sha=sha,
        expected_base_sha=base_sha,
        source_tested_sha=tested_sha,
        idempotency_key=idem_key,
    )
    assert art.source_tested_sha == tested_sha
    finalize_cas_state(
        lease,
        promoted_head_sha=sha,
        promoted_base_sha=base_sha,
        promoted_tested_sha=tested_sha,
        preview_sha=art.preview_sha,
        pending_op=None,
        pending_key=None,
    )
    add_label(live_pr, "preview-ready")
    return "PROMOTE_TO_PREVIEW"
```
