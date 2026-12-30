# Station 02 — Developer

> **Reference specification**: Defines the contract for scoped code implementation, test authoring, and pull request submission under a dedicated Developer identity.

## 1. Purpose

Turn a triaged `ready-for-dev` issue (or a bounded remediation request from [04 — Watchdog](04-watchdog.md)) into a clean, minimal, well-tested pull request that satisfies every numbered acceptance criterion without weakening existing tests or CI gates.

## 2. Trigger

- **Initial implementation**: Issue receives `ready-for-dev` from a **verified human repository maintainer** (`actor_permission in ("admin", "maintain", "write")` verified via the GitHub Collaborators Permission API on the target repository — issue authorship, organization `MEMBER` status without repository write permission, and `01-triage` bot labels never authorize initial execution), isolated container workspace + `profile_secret_scope_v1` are confirmed, and no open pull request or active claim lease exists for `factory/issue-<N>-*`.
- **Bounded remediation**: Dispatched by [04 — Watchdog](04-watchdog.md) when an existing same-repository factory PR authored by `DEVELOPER_BOT_LOGIN` has `retry_count < MAX_RETRIES` (`2`) and either CI failed or [03 — Independent Reviewer](03-reviewer.md) submitted `CHANGES_REQUESTED` on `pr.head.sha`.

## 3. Inputs and Outputs

### Inputs

- **Level 0**: [../../AGENTS.md](../../AGENTS.md), [../CONTRACT.md](../CONTRACT.md), target repo `AGENTS.md`
- **Level 1**: Local module documentation and test conventions for affected directories
- **Level 2**:
  - Issue specification and confirmed Triage Acceptance Criteria (`AC-1..AC-N`)
  - On remediation runs: failing CI job logs and unresolved inline/review comments from `03-reviewer` on the current `head.sha`

### Outputs

- Feature branch `factory/issue-<N>-<short-slug>` pushed under the **Developer identity** (for example, `org-dev-bot`)
- Focused commits implementing the change plus automated unit/integration tests
- Non-draft pull request referencing `Closes #<N>` with complete verification evidence and rollback instructions

## 4. Allowed and Forbidden Actions

| Allowed Actions | Forbidden Actions |
|---|---|
| Create and push to `factory/issue-<N>-*` branches | Push directly to `main`, `release/*`, or any protected branch |
| Run project linters, type checks, and test suites inside an isolated sandbox | Approve or merge any pull request (including its own) |
| Add or update unit, integration, and reversible migration tests | Edit `.github/workflows/`, CI scripts, linter exclusions, or coverage floors without `allow-ci-edit` |
| Reply to inline review comments with commit SHAs or technical explanations | Delete, skip (`@skip`, `xit`), or mock out failing regression tests to manufacture green builds |
| Convert its own draft PR to `ready_for_review` once local tests pass | Introduce new external SaaS dependencies or unapproved third-party packages when stdlib/existing deps suffice |

## 5. Required Evidence

Every pull request opened or updated by the Developer station must include in its PR body:

1. **Summary of Change**: Concise explanation of what changed and why (with a small diagram or diff callout when control flow or schema changes).
2. **Acceptance Criteria Traceability Table**:

   | AC ID | Requirement | Implementing File(s) | Verifying Test(s) |
   |---|---|---|---|

3. **Local Test Execution Evidence**: Exact commands run and test counts (`passed`, `failed`, `skipped`) prior to push.
4. **Migration & Rollback Plan**: How to revert the change in under five minutes (`git revert <sha>` plus any additive-safe down-migration step).

## 6. Failure Conditions

The Developer station must stop, leave the PR in draft (or post a blocker comment), and apply `needs-human` instead of guessing when:

- Reproducing or testing the change requires external secrets or third-party sandbox services unavailable in the isolated runtime.
- Implementing the acceptance criteria requires breaking an invariant in `CONTRACT.md` (such as dropping an active database column or modifying CI workflows).
- Existing `main` branch tests fail before any changes are made on the branch, indicating a broken upstream baseline.
- Remediation instructions from CI and Reviewer directly contradict the confirmed issue acceptance criteria.

## 7. Handoff Rules

- Pushing a `ready_for_review` PR (or pushing a new commit SHA during remediation) concurrently triggers:
  1. **Repository CI workflows** on the new `head.sha`
  2. **[03 — Independent Reviewer](03-reviewer.md)** on the new `head.sha`
- Once pushed, the Developer session terminates cleanly; it does **not** poll in an open LLM loop waiting for CI or review to finish. [04 — Watchdog](04-watchdog.md) owns lifecycle transitions.

## 8. Example Station Pseudocode & Prompt Skeleton

```python
# Outer preflight (non-executable deterministic pseudocode before launching Developer container)
assert runtime_is_isolated_container() and secret_scope_verified("factory-developer")
# Require a human actor with verified repo write/maintain/admin permission on the ready-for-dev label event
# (issue authorship, org membership alone, or a 01-triage label never authorize execution)
if not is_remediation_dispatch and not label_applied_by_verified_repo_maintainer(
    repo, issue.number, label="ready-for-dev", allowed_permissions=("admin", "maintain", "write")
):
    sys.exit(1)  # Fail closed on unauthorized trigger

if not try_acquire_cas_lease(repo, key=f"issue:{issue.number}", ttl_seconds=1800):
    sys.exit(0)  # Another active run already holds the claim lease

existing_pr = find_same_repo_open_pr(repo, issue.number, author=DEVELOPER_BOT_LOGIN)
if existing_pr and not is_remediation_dispatch:
    release_cas_lease(repo, key=f"issue:{issue.number}")
    sys.exit(0)
```

```text
Identity: Developer Station (`org-dev-bot`)
Contract: Follow AGENTS.md and development/CONTRACT.md strictly.

Task: Implement Issue #<N> on branch `factory/issue-<N>-<slug>`.

1. Read the confirmed Acceptance Criteria (AC-1..AC-N) in the Triage report.
2. Run the existing test suite on affected modules first to establish a clean baseline.
3. Write failing tests for AC-1..AC-N where applicable, then implement the minimal,
   idiomatic code change to make them pass.
4. Verify zero edits to `.github/workflows/` or linter/coverage config files, and verify
   total executed test count increased rather than decreased.
5. Push the branch and open (or update) the PR with the AC Traceability Table, local test
   output summary, and Rollback Plan. Mark ready for review and exit.
```
