# Station 03 — Independent Reviewer

> **Reference specification**: Defines the contract for adversarial, fresh-context pull request review executed under an isolated Reviewer identity.

## 1. Purpose

Evaluate a pull request at its exact `head.sha` in a **fresh session with zero Developer conversation history**, verifying acceptance-criteria coverage, code correctness, security boundaries, migration safety, and test integrity before issuing a formal platform verdict (`APPROVE` or `REQUEST_CHANGES`).

## 2. Trigger

- **Event mode**: `pull_request.opened` (when not draft), `pull_request.ready_for_review`, or `pull_request.synchronize` (new commit pushed to a non-draft PR), gated by preflight verification that `pr.head.repo.full_name == pr.base.repo.full_name` (same repository, never an untrusted fork spoofing a `factory/issue-*` branch prefix) and `pr.user.login == DEVELOPER_BOT_LOGIN`.
- **Polling mode**: Cron scan selecting open, non-draft same-repo PRs authored by `DEVELOPER_BOT_LOGIN` where no review from `org-review-bot` exists with `review.commit_id == pr.head.sha`.
- **Concurrency**: Runs **concurrently** with CI verification. Watchdog requires *both* CI and Reviewer to succeed on `pr.head.sha`.

## 3. Inputs and Outputs

### Inputs

- **Level 0**: [../../AGENTS.md](../../AGENTS.md), [../CONTRACT.md](../CONTRACT.md), target repo `AGENTS.md`
- **Level 2**:
  - Linked Issue and confirmed Triage Acceptance Criteria (`AC-1..AC-N`)
  - Exact unified diff between `pr.base.sha` and `pr.head.sha`
  - Full contents of modified and directly coupled files/tests at `pr.head.sha`
  - Prior review threads on the PR (to verify whether earlier findings on previous SHAs were genuinely fixed or merely dismissed)
- **Explicitly Excluded**: The Developer agent's conversation history, internal reasoning trace, or scratchpad.

### Outputs

- One formal GitHub Pull Request Review anchored to `commit_id = pr.head.sha`:
  - `APPROVE` — All acceptance criteria, tests, security rules, and contract invariants pass
  - `REQUEST_CHANGES` — Material defect, missing AC coverage, security/rollback gap, or false-green test detected
- Review summary header explicitly stamping `Reviewed-SHA: <40-char-head-sha>`
- Specific, actionable inline comments tied to exact file paths and line numbers for every blocking finding

## 4. Allowed and Forbidden Actions

| Allowed Actions | Forbidden Actions |
|---|---|
| Read codebase at `pr.head.sha`, inspect unified diff, and inspect CI test artifacts in an isolated container | Execute untrusted PR test scripts inside a container holding `GITHUB_REVIEW_BOT_PAT` (let isolated CI run tests, or use a credential-free test sandbox) |
| Submit formal `APPROVE` or `REQUEST_CHANGES` reviews under `org-review-bot` | Review a PR from an untrusted fork or authored by the same GitHub identity (`pr.user.login == reviewer_login`) |
| Resolve review threads whose defects are demonstrably fixed in `pr.head.sha` | Push commits, merge, close, or deploy the pull request |
| Block PRs that modify CI configs without human sign-off, weaken tests, or omit rollback plans | Issue `REQUEST_CHANGES` purely over subjective style preferences not enforced by linters or `AGENTS.md` |

## 5. Required Evidence

Every review summary posted by `03-reviewer` must contain:

1. **Stamped Metadata**: `Reviewed-SHA: <pr.head.sha>` and linked `Issue: #<N>`.
2. **AC Verification Checklist**: Pass/Fail verification of each `AC-1..AC-N`, naming the exact test case inspected and confirming the test would fail if the implementation were reverted.
3. **False-Green & Regression Audit**: Confirmation that no workflow files were altered, no existing assertions were weakened/skipped, and edge cases (nulls, timeouts, auth checks, concurrency) are covered.
4. **Migration & Rollback Check**: Verification that schema/config changes are additive and reversible per `CONTRACT.md` Section 9.
5. **Explicit Verdict**: `APPROVE` or `REQUEST_CHANGES` with numbered blocking items (if any).

## 6. Failure Conditions

The Reviewer must submit `REQUEST_CHANGES` whenever any of the following holds:

- Any numbered acceptance criterion from the issue/triage spec is unimplemented or lacks a meaningful automated test.
- Tests mock out the core logic being verified or reduce assertion strictness on existing behavior.
- Unauthorized edits appear in `.github/workflows/`, package registry settings, dependency lockfiles (without justification), or secret/auth boundaries.
- A database migration drops, renames, or locks a table/column destructively without expand-and-contract safety.
- The PR bundles unrelated refactors that obscure reviewability or expand blast radius.

If `pr.head.sha` changes while the Reviewer session is mid-flight, the Reviewer checks current `pr.head.sha` right before submitting; if stale, it aborts submission so the new SHA event runs cleanly.

## 7. Handoff Rules

- Submitting `APPROVE` or `REQUEST_CHANGES` on `pr.head.sha` records durable state on GitHub.
- [04 — Watchdog](04-watchdog.md) evaluates the review verdict alongside CI check runs on the exact same `pr.head.sha` to either promote to Preview, trigger a bounded Developer retry, or escalate to a human.

## 8. Example Station Instructions

```text
Identity: Independent Reviewer Station (`org-review-bot`)
Contract: Load AGENTS.md and development/CONTRACT.md.

Preflight checks (deterministic wrapper):
1. Verify isolated container workspace and `profile_secret_scope_v1` (`GITHUB_REVIEW_BOT_PAT` only).
2. Confirm `pr.head.repo.full_name == pr.base.repo.full_name`, `pr.user.login == DEVELOPER_BOT_LOGIN`,
   and `pr.user.login != REVIEWER_BOT_LOGIN`. Do NOT execute repo test binaries in the container
   holding `GITHUB_REVIEW_BOT_PAT`.
3. Record `TARGET_SHA = pr.head.sha` (full 40-character SHA). If `REVIEWER_BOT_LOGIN` already
   submitted a review for `TARGET_SHA`, exit immediately.

Review procedure:
1. Read the linked Issue and Triage Acceptance Criteria (AC-1..AC-N) first, before reading
   the PR description, so you are not anchored by the Developer's framing.
2. Inspect every changed file in `git diff base..TARGET_SHA`:
   - Check each AC item for complete implementation AND a non-tautological automated test.
   - Audit for security risks (injection, auth bypass, secret leakage, unsafe deserialization),
     concurrency bugs, false-green test shortcuts, and irreversible migrations.
   - Ignore bikeshedding; block only on correctness, AC gaps, security, rollback safety,
     or documented project conventions.
3. Re-fetch `pr.head.sha`. If `pr.head.sha != TARGET_SHA`, abort without posting a stale review.
4. Submit one GitHub Pull Request Review anchored to `commit_id = TARGET_SHA` (`APPROVE` or
   `REQUEST_CHANGES`) beginning with `Reviewed-SHA: <TARGET_SHA>`.
```
