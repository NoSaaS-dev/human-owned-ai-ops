# Software Delivery Engineering Contract

This contract defines the mandatory invariants for AI-assisted software delivery. Every station under `development/stations/` loads this file at **Level 0** and treats its rules as hard constraints.

---

## 1. Developer, Reviewer, and Runtime Isolation

The agent that writes code and the agent that reviews code must operate under **verified separate platform identities, isolated filesystems, and isolated secret scopes**:

- **Distinct platform identities (verified, not assumed)**: Use two separate GitHub user service accounts (for example, `org-dev-bot` and `org-review-bot`) or **two distinct GitHub Apps**. Do **not** use two installations of the same GitHub App — they resolve to the same bot login (`app-slug[bot]`) and fail platform author/reviewer inequality. Stations verify `developer_login != reviewer_login` via the Git host API at preflight.
- **Separate container workspaces and secret scopes**: Opening a new chat session isolates message history only; it does **not** isolate a shared local checkout, host-process environment, or shared secret store. `02-developer` and `03-reviewer` must run in separate per-run container workspaces where each container receives **only** its station's credential. If workspace or secret isolation cannot be verified, privileged multi-identity runs must halt (fail closed).
- **Separate untrusted test execution from review credentials**: Executing `pytest`, `go test`, or `npm test` on a pull request runs arbitrary code from the PR diff. Never run untrusted PR scripts inside a container holding `GITHUB_REVIEW_BOT_PAT`; let isolated CI execute test suites, while `03-reviewer` inspects the diff and CI outputs without exposing review-publishing tokens to untrusted code.
- **Platform permissions vs prompt rules**:
  - Enable branch protection on `main` requiring at least one formal pull request approval, *"Dismiss stale pull request approvals when new commits are pushed"*, and *"Require review from someone other than the last pusher"*.
  - Scope tokens minimally while recognizing actual GitHub permission granularity:
    - Triage identity: `issues:write`, `contents:read` (no branch push or PR write access).
    - Developer identity: `contents:write` (blocked from `main` by branch protection), `pull_requests:write` (cannot self-approve own PR on GitHub).
    - Reviewer identity: `contents:read`, `pull_requests:write` (note: on GitHub, `pull_requests:write` allows submitting reviews, comments, and PR metadata/state edits, while `contents:read` + branch protection prevent pushing commits or merging to protected `main`).
- **Trusted authorization gate**: Neither issue authorship, nor organization membership alone, nor a bot-applied `01-triage` label (`triage-proposed-ready`), nor a `factory/issue-*` branch prefix, nor edits to a domain `README.md` can authorize privileged execution by itself. Initial `02-developer` runs require a human maintainer with API-verified repository permission (`admin`, `maintain`, or `write` on the target repository) to apply `ready-for-dev`, and downstream stations require `pr.head.repo.full_name == pr.base.repo.full_name` and `pr.user.login == DEVELOPER_BOT_LOGIN`.

## 2. Explicit Acceptance Criteria Verification

No Developer run starts without testable acceptance criteria (AC) confirmed during [01-triage](stations/01-triage.md):

- Every issue marked `ready-for-dev` must list numbered, observable acceptance criteria and out-of-scope boundaries.
- The Developer PR description must include an **Acceptance Criteria Traceability Table** mapping each AC item to the specific automated test(s) and code paths that verify it.
- The Independent Reviewer fails (`CHANGES_REQUESTED`) any PR where an acceptance criterion lacks either implementation or a corresponding test that would fail if the behavior regressed.

## 3. Exact Revision Binding (`head`, `base`, `tested`, and `preview` SHAs)

Track four distinct 40-character Git revisions explicitly rather than assuming a single SHA covers every stage:

1. **`pr_head_sha` (`pr.head.sha`)**: Current tip commit of the pull request branch. Any new push invalidates prior approvals and `preview-ready` status immediately.
2. **`pr_base_sha` (`pr.base.sha`)**: Target base branch commit (such as `main`).
3. **`tested_commit_sha` (CI merge-ref nuance)**: On GitHub Actions `pull_request` events, default `actions/checkout` tests the temporary merge ref `refs/pull/<N>/merge` combining `pr_head_sha` into `pr_base_sha` ([GitHub Actions `pull_request` trigger docs](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request)), even though `check_suite.head_sha` reports `pr_head_sha`. CI jobs must record `(pr_head_sha, pr_base_sha, tested_commit_sha, tests_executed)` in a structured summary/artifact so Watchdog does not infer tested tree state from `check_suite.head_sha` alone.
4. **`preview_sha`**: Exact commit/artifact deployed to the preview environment for human acceptance.

- Every review submitted by [03-reviewer](stations/03-reviewer.md) binds to `commit_id = pr_head_sha` and includes `Reviewed-SHA: <40-char-pr_head_sha>` in its body (7-character prefixes in dashboards are display shorthand only).
- Right before promoting to Preview or performing an automated staging merge, [04-watchdog](stations/04-watchdog.md) re-fetches the PR to confirm `pr.head.sha` has not moved and passes the expected SHA (`sha = pr_head_sha`; see [GitHub REST Pull Request Merge API](https://docs.github.com/en/rest/pulls/pulls#merge-a-pull-request)).

## 4. Review Freshness

- Enabling *"Dismiss stale pull request approvals when new commits are pushed"* in branch protection is mandatory.
- If a PR already marked `preview-ready` experiences a new `pr.head.sha`, a **base-branch change (`pr.base.sha` moves)**, a **new human `CHANGES_REQUESTED` review**, a **new failing/pending CI check**, or a **broken tested-to-deployed preview artifact binding**, Watchdog immediately strips `preview-ready` and re-evaluates readiness before returning any `NOOP`.
- Non-clean mergeability states (`dirty`, `unknown`, `blocked`, `behind`) never consume code-fix retries.

## 5. Prevention of False-Green CI

A green checkmark on a hollow pipeline is worse than no CI at all. To prevent "false-green" runs:

1. **Protected CI definitions**: `02-developer` is **forbidden** from editing `.github/workflows/`, CI runner configs, linter ignore lists, or test coverage thresholds unless **both** a human-applied `allow-ci-edit` label **and** a fresh `APPROVED` review on `pr.head.sha` from a **human maintainer** are present.
2. **Per-suite non-zero test execution check**: Every test job in `REQUIRED_CI_CHECKS` must assert `tests_executed > 0` for that specific suite on its **latest check attempt** from the trusted CI app (`github-actions`), failing closed if discovery runs zero tests or skips integration suites.
3. **No weakened assertions**: The Independent Reviewer treats deleted tests, `@skip` / `xit` annotations, broadened exception catches, or tautological mocks (mocking the unit under test) as automatic `REQUEST_CHANGES` blockers.
4. **Explicit required-check allowlist**: Watchdog verifies every named check in `REQUIRED_CI_CHECKS` (`lint`, `unit-tests`, `integration-tests`, `migration-check`) exists and succeeded on the latest attempt for `pr.head.sha` — never a vacuous *"no checks failed"* query.

## 6. Bounded Retries

Automated remediation loops must always terminate:

- **Maximum automated fix cycles**: `MAX_RETRIES = 2` (1 initial implementation + at most 2 automated remediation pushes on a PR).
- Each time `04-watchdog` routes a failed CI run or `CHANGES_REQUESTED` review back to `02-developer`, it increments an explicit state counter (`retry-count: N` in Watchdog KV state or structured PR metadata).
- When `retry_count >= MAX_RETRIES` and the PR is still not passing both CI and review, Watchdog **stops dispatching** the Developer agent, applies `needs-human`, posts a concise failure summary linking the failing check/review, and surfaces the blocker in [Cockpit](../cockpit/README.md).

## 7. Duplicate Execution Prevention

Webhooks can deliver twice and cron pollers can overlap. Every station must enforce idempotency:

- **Atomic transition claim & fail-closed external reconciliation**: Simple non-atomic KV writes do not prevent two concurrent polls from double-dispatching, and a CAS lease alone does not prove whether an external HTTP call succeeded before a process crash. Stations and Watchdog combine a CAS lease `(repo, pr_or_issue_number, lease_expires_at)` with a deterministic `idempotency_key`: if an expired unfinalized external call cannot be confirmed via read-only lookup by key, Watchdog fails closed to `needs-human` (`ESCALATE_AMBIGUOUS_SIDE_EFFECT`) rather than blindly re-executing or looping recovery.
- **SHA-keyed review deduplication**: `03-reviewer` checks whether an active review from `org-review-bot` already exists for `(repo, pr_number, pr.head.sha)`. If present, it exits immediately without posting duplicate comments.
- **Single trigger path**: Never combine a label trigger, reviewer-assignment trigger, and `@bot` mention comment on the same transition; pick exactly one canonical trigger per station.

## 8. Deterministic Delivery Controls

Decisions that gate branch promotion, retry counting, and escalation belong in **deterministic code**, not in LLM prompts:

- [04-watchdog](stations/04-watchdog.md) runs as a standard script (Python/Go/TypeScript) with zero LLM calls.
- Given the same GitHub PR payload, review list, check runs, and retry state, Watchdog always produces the exact same transition.

## 9. Product Acceptance, Rollback, and Human Release

Automation prepares verified release candidates; humans own production impact.

- **Preview verification**: Changes that pass Watchdog deploy to a staging or ephemeral preview environment first. User-facing flows and data migrations undergo product acceptance against preview before production promotion.
- **Reversible changes by default**:
  - Database migrations must follow expand-and-contract discipline (additive schema changes first; never drop or rename active columns in the same release as application code).
  - Every PR touching persistent state, auth, billing, or external webhooks must document an explicit **Rollback Plan** (`< 5 minutes` to restore prior behavior via `git revert` or release rollback).
- **Human-controlled production release**: No automated station has credentials to deploy to production infrastructure, publish public package releases, or run destructive production migrations. A named human owner authorizes every production release.
