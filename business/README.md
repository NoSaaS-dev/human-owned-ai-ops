# Business Management Architecture

> **Management doesn't have a compiler.** You cannot write a unit test that proves a pricing change, a new consulting offer, or a marketing campaign will succeed before meeting real customers.

Because commercial feedback is delayed, noisy, and expensive to reverse, business operations require a different AI architecture from software development:

- **No permanent autonomous committees**: Multi-agent boards that message each other continuously generate eloquent consensus around untested assumptions while diffusing human responsibility.
- **Expert roles invoked on demand in fresh sessions**: You invoke one proposing **Driver** role when you have a concrete business problem, capture the proposal in a structured **Decision Card**, and test it against independent **Controller** roles in separate fresh sessions.
- **Human accountability and delayed outcome reviews**: A human owner signs every commitment and evaluates actual results against initial assumptions 30–90 days later.

---

## Operating Flow

![Routine work goes to the role owner. Material and critical decisions require a card, independent review and a human decision.](../assets/diagrams/business-decisions.svg)

Use the [decision rules](decisions/README.md) to select the highest tier triggered by the full commitment across all roles. Check Critical triggers first, including hiring and a projected reserve below $165,000.

In the Northstar Relay example, Routine work requires **all four conditions** — at most $500 in direct cash, at most 8 total hours, no external offer or pricing pilot or change to an SLA or contract, and a projected cash reserve of at least $165,000. The role owner executes and logs Routine work without a controller session.

For Material or Critical decisions, the driver commits a six-field card. Required controllers review the same SHA in separate fresh sessions. Apply **VETO > CHALLENGE > PASS** across all verdicts.

| Verdict | Next step |
|---|---|
| PASS | Send the proposal to the owner only if no controller issued CHALLENGE or VETO. |
| CHALLENGE | Unless a controller issued VETO, address all challenges in at most one consolidated revision, then send the proposal to the owner for a decision. |
| VETO | Stop immediately and escalate to the owner. Only the owner may override a veto, with written risk acceptance in `Human Decision`. |

For Material and Critical decisions, obtain explicit owner approval and schedule the outcome review before execution. Critical decisions require both controllers, written risk acceptance and reviews at 30 and 90 days. Use actual results to update the snapshot or charter, or supersede the decision.

**Routine example** — Hannah spends 3 hours and $0 refreshing screenshots in an existing migration guide. The reserve stays above $165,000 and no offer, pricing, SLA or contract terms change. She ships the update and logs it in `relations-director/STATE.md` without a controller session.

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
