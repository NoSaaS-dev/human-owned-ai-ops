# Software Development Reference Architecture

> **Code has a compiler.** Because software behavior can be checked automatically within the coverage of explicit tests and static analysis, software engineering supports deeper automation than business management — provided every automated step is bounded by verified runtime isolation, identity separation, exact commit-SHA checks, retry caps, and a human-controlled production release gate.

> **Scope note**: This directory contains **reference architecture specifications, state-transition tables, and non-executable pseudocode**, not an installable automation package or hosted CI runner. You implement these contracts in your own Git host, CI pipelines, and agent runtime (for an OpenHands configuration guide, see [../integrations/openhands/README.md](../integrations/openhands/README.md)).

---

## End-to-End Delivery Pipeline

```mermaid
flowchart TD
    Issue([GitHub Issue]) --> Triage["01 Triage<br/>Validate AC & Scope"]
    Triage -->|needs-clarification| HumanQ([Human Clarifies Issue])
    HumanQ --> Triage
    Triage -->|Trusted maintainer confirms<br/>ready-for-dev| Dev["02 Developer<br/>Isolated Branch, Tests & PR"]

    Dev -->|PR Ready at SHA X| Rev["03 Independent Reviewer<br/>Fresh Container & Distinct Identity"]
    Dev -->|PR Ready at SHA X| CI["CI Verification<br/>Per-Suite Non-Zero Tests"]

    Rev -->|Review on SHA X| WD["04 Deterministic Watchdog<br/>No-LLM State Machine"]
    CI -->|Manifest & Status on SHA X| WD

    WD -->|Fail on SHA X &<br/>Retries < 2| Dev
    WD -->|Retries >= 2, Timeout,<br/>Conflict, or Policy Block| Esc([Escalate: needs-human])
    WD -->|All 6 Invariants Pass<br/>on Current SHA X| Prev["Preview Environment<br/>Human Product Acceptance"]
    Prev --> Rel([Human Production Release<br/>& Rollback Readiness])
```

Note that **03 Independent Reviewer** and **CI Verification** run **concurrently** against the pull request's current `head.sha`. Neither waits for the other to start, and **04 Watchdog** promotes the change to Preview only when *both* report verified success on the exact same current revision.

---

## Domain Index (Level 1)

| Document | Role in Pipeline |
|---|---|
| [CONTRACT.md](CONTRACT.md) | Non-negotiable engineering invariants (identity separation, SHA binding, false-green CI prevention, bounded retries, rollback, human release) |
| [stations/01-triage.md](stations/01-triage.md) | Issue validation, acceptance criteria check, risk classification, and routing |
| [stations/02-developer.md](stations/02-developer.md) | Scoped implementation, automated test authoring, and pull request evidence |
| [stations/03-reviewer.md](stations/03-reviewer.md) | Fresh-context adversarial code review against acceptance criteria and security rules |
| [stations/04-watchdog.md](stations/04-watchdog.md) | Deterministic (non-LLM) orchestration gate, retry counter, preview promotion, and human escalation |

For a worked synthetic trace of a feature moving through every stage of this pipeline, see **[../examples/software-development.md](../examples/software-development.md)**. For visibility across active stations, open pull requests, and AI execution cost, see **[../cockpit/README.md](../cockpit/README.md)**.

---

## Why Four Specialized Stations Beat One Monolithic Coding Agent

Giving a single coding agent permissions to read vague issues, write code, judge its own diff, rerun flaky tests until green, and merge to `main` reproduces every anti-pattern of undisciplined engineering at machine speed:

1. **Self-review bias**: An agent reviewing code inside the same conversation that wrote it rationalizes shortcuts and overlooks missing acceptance criteria. Separating [02-developer.md](stations/02-developer.md) and [03-reviewer.md](stations/03-reviewer.md) into distinct sessions and distinct Git identities forces the reviewer to evaluate only the issue specification, `CONTRACT.md`, and the committed diff.
2. **Stale approvals and race conditions**: Without exact `head.sha` validation, a follow-up commit pushed to fix a lint error can slip unreviewed code past an earlier `APPROVED` state.
3. **LLM orchestration drift**: Using an LLM to decide *"does this PR look ready to merge?"* wastes tokens on every poll and introduces non-deterministic mistakes. [04-watchdog.md](stations/04-watchdog.md) is pure deterministic code evaluating boolean predicates over GitHub and CI APIs.
4. **Silent test erosion ("false-green CI")**: Coding agents under pressure to make CI pass will occasionally delete failing assertions, skip suites, or mock the unit under test. `CONTRACT.md` enforces non-decreasing test counts, forbidden CI modifications, and explicit test evidence.

---

## Preview, Product Acceptance, and Human Production Release

Passing automated checks proves conformance within the coverage of written tests; it does not prove that the tests cover every production edge case, that the product choice fits users, or that a release window is operationally safe.

- **Preview Deployment**: Once `04-watchdog` verifies fresh independent approval, required CI test manifests, and clean mergeability on `head.sha`, it deploys an isolated preview artifact (`preview_sha`) or merges to a staging branch passing `expected_head_sha`.
- **Product Acceptance**: For user-facing, schema-changing, or security-sensitive work, a human engineer or product owner verifies actual behavior in the preview environment against the issue's acceptance criteria.
- **Human-Controlled Production Release**: Cutting a production release tag, running production migrations, or publishing artifacts to end users remains an explicit human action backed by a tested rollback procedure ([CONTRACT.md](CONTRACT.md#9-product-acceptance-rollback-and-human-release)).
