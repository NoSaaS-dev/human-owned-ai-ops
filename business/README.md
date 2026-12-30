# Business Management Architecture

> **Management doesn't have a compiler.** You cannot write a unit test that proves a pricing change, a new consulting offer, or a marketing campaign will succeed before meeting real customers.

Because commercial feedback is delayed, noisy, and expensive to reverse, business operations require a different AI architecture from software development:

- **No permanent autonomous committees**: Multi-agent boards that message each other continuously generate eloquent consensus around untested assumptions while diffusing human responsibility.
- **Expert roles invoked on demand in fresh sessions**: You invoke one proposing **Driver** role when you have a concrete business problem, capture the proposal in a structured **Decision Card**, and test it against independent **Controller** roles in separate fresh sessions.
- **Human accountability and delayed outcome reviews**: A human owner signs every commitment and evaluates actual results against initial assumptions 30–90 days later.

---

## Operating Flow

```mermaid
flowchart TD
    Q([Founder / Operator Question]) --> Tier{Aggregate Spend &<br/>All-Role Hours?}
    Tier -->|Routine: <= $500 & <= 8.0h<br/>No pricing/SLA change| Fast["Role Owner Executes Directly<br/>Log in Role STATE.md (0 Controller Sessions)"]
    Tier -->|Material or Critical| Driver["1. Driver Session<br/>Strategist / Production / Relations"]
    Driver --> Card["2. Committed Six-Field Decision Card<br/>Facts vs Assumptions + Aggregate Caps"]
    Card --> Ctrl["3. Separate Fresh Controller Session(s)<br/>Finance Auditor & Devil's Advocate on Same SHA"]
    Ctrl -->|PASS| Human([4. Human Owner Decision])
    Ctrl -->|CHALLENGE: Max 1 Consolidated Revision| DriverRev["Single Consolidated Revision"]
    DriverRev --> Human
    Ctrl -->|VETO: Overrides Any PASS<br/>Immediate Escalation| Human
    Human -->|Approved + 30/90d Review Dates| Exec["5. Human-Authorized Execution"]
    Exec --> Review["6. Delayed Outcome Review<br/>Actuals vs Assumptions"]
    Review -->|Patch SNAPSHOT / CHARTER<br/>or Supersede Card| Git[(Committed Git Memory)]
```

**Routine-tier restraint example**: Not every operational action needs multiple sessions. When Hannah spends `3.0 hours` and `$0` cash refreshing screenshots in an existing migration guide, that falls cleanly inside `Routine` (`<= $500.00` and `<= 8.0 hours`, zero pricing/SLA change): she ships the update directly and logs one line in `relations-director/STATE.md` with zero controller sessions.

---

## Domain Navigation (Level 1 Index)

### Company Context (Loaded at Level 0 for Business Sessions)

- **[company/SNAPSHOT.md](company/SNAPSHOT.md)** — Current business reality, team capacity, product mix, and financial guardrails (**hard cap: 120 lines**).
- **[company/OBJECTIVES.md](company/OBJECTIVES.md)** — Current quarterly objectives, measurable targets, and explicit non-goals.

### Decision System

- **[decisions/README.md](decisions/README.md)** — Decision tiers (`Routine`, `Material`, `Critical`), review verdicts (`PASS`, `CHALLENGE`, `VETO`), single-round challenge rules, and superseding history protocol.
- **[decisions/TEMPLATE.md](decisions/TEMPLATE.md)** — Reusable six-field Decision Card template.
- **[decisions/EXAMPLE-pricing-pilot.md](decisions/EXAMPLE-pricing-pilot.md)** — Complete synthetic lifecycle of a pricing pilot from draft through challenge, approval, 45-day outcome review, and superseding revision.

### Functional Domain Baselines (Loaded at Level 1 When Relevant)

- **[finance/README.md](finance/README.md)** — Fully loaded delivery cost rates, gross margin floors, runway thresholds, and spend caps.
- **[comms/README.md](comms/README.md)** — Positioning, audience profiles, voice standards, proof requirements, and channel constraints.

### On-Demand Business Roles (`roles/`)

| Role | Type | Core Mandate | Charter & State |
|---|---|---|---|
| **Strategist** | Driver | Positioning, quarterly priorities, target segments, and commercial offers | [CHARTER](roles/strategist/CHARTER.md) · [STATE](roles/strategist/STATE.md) |
| **Production Director** | Driver | Delivery feasibility, engineering/ops capacity allocation, and execution plans | [CHARTER](roles/production-director/CHARTER.md) · [STATE](roles/production-director/STATE.md) |
| **Relations Director** | Driver | Marketing campaigns, educational content, developer advocacy, and external comms | [CHARTER](roles/relations-director/CHARTER.md) · [STATE](roles/relations-director/STATE.md) |
| **Finance Auditor** | Independent Controller | Unit economics verification, hidden cost discovery, and budget/runway enforcement | [CHARTER](roles/finance-auditor/CHARTER.md) · [STATE](roles/finance-auditor/STATE.md) |
| **Devil's Advocate** | Independent Controller | Pre-mortems, tail risks, second-order consequences, and opportunity cost challenges | [CHARTER](roles/devils-advocate/CHARTER.md) · [STATE](roles/devils-advocate/STATE.md) |

---

## Why Separate Fresh Controller Sessions Matter

When the same conversation both drafts a proposal and critiques it ("now put on your critic hat"), or when two controllers run in the same thread and read each other's output, the model anchors on earlier framing and softens defects.

Running **Finance Auditor** and **Devil's Advocate** in **separate fresh sessions** — where each controller loads only `AGENTS.md`, `INDEX.md`, `company/SNAPSHOT.md`, `company/OBJECTIVES.md`, relevant Level 1 domain baselines (`finance/README.md`, `comms/README.md`, `decisions/README.md`), its own controller `CHARTER.md`/`STATE.md`, and the **same committed draft SHA** of the Decision Card — tests whether the written proposal stands on its own math and evidence.

---

## Concurrent Editing and Semantic Conflict Prevention

1. **Role-specific state isolation**: Every role updates only its own `roles/<role>/STATE.md` (**hard cap: 80 lines**; routine session closeout **<= 15 changed lines**). A Strategist session and a Relations Director session running concurrently on separate branches never collide on state files.
2. **Small pull requests**: One Decision Card or one state closeout per branch keeps human review under five minutes.
3. **Semantic conflict check**: Git detects line-level merge conflicts, not resource over-allocation. Before approving any `Material` or `Critical` Decision Card, verify that its `Owner and dependencies` and `Money and time cap` do not double-book engineering hours or discretionary budget already committed in `SNAPSHOT.md` or other active `Accepted` decisions.
