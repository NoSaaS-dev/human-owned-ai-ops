# DEC-YYYY-NNN: [Short Action-Oriented Title]

- **Status**: `Draft` | `Proposed` | `Challenged` | `Accepted` | `Rejected` | `Outcome Reviewed` | `Superseded by DEC-YYYY-NNN`
- **Decision Tier**: `Routine` | `Material` | `Critical` *(classify by highest aggregate trigger across total cash & all-role hours)*
- **Date Proposed**: `YYYY-MM-DD`
- **Proposing Role**: `Strategist` | `Production Director` | `Relations Director`
- **Human Decision Owner**: `[Name]`
- **Outcome Review Schedule**: `30-Day Review: YYYY-MM-DD` · `90-Day Review: YYYY-MM-DD` *(both required for `Critical`; single review date required for `Material`; optional interim checkpoint e.g. `45-Day Pilot Close: YYYY-MM-DD`)*
- **Supersedes**: `None` *(or `DEC-YYYY-NNN — one-line reason`)*
- **Superseded by**: `None` *(filled only if later replaced; add 1–2 sentence explanation)*

---

## Core Decision Card (Six Fields)

### 1. Expected Business Result
State the specific commercial, product, or operational outcome expected — not merely the deliverable produced. Link to the active objective in `company/OBJECTIVES.md`.

### 2. Owner and Dependencies
- **Execution Owner**: `[Named human]`
- **Internal Capacity Dependencies**: `[Exact hours needed by person/role and confirmation against SNAPSHOT.md caps]`
- **External Prerequisites**: `[Client inputs, third-party approvals, or upstream releases required]`

### 3. Deadline
- **Launch / Delivery Date**: `YYYY-MM-DD`
- **Pilot / Evaluation Window End**: `YYYY-MM-DD`

### 4. Money and Time Cap
- **Aggregate Direct Cash Spend Cap**: `$X,XXX` *(hard ceiling across full authorization without re-approval; track actual spent separately)*
- **Per-Unit All-Role Labor Cap**: `XX.X hours` (`[role breakdown counted once]` + mandatory `>= 20%` handover reserve = `$X,XXX` direct labor; standalone direct gross margin `XX.X%` vs `>= 60.0%` floor)
- **Aggregate Program Labor Commitment**: `XX.X total hours` across `[N units/clients + one-time prep]` (`$X,XXX` total internal labor cost -> determines `Material` `<= 25.0h` vs `Critical` `> 25.0h` tier)

### 5. Measurable Success Criterion
State the exact numerical threshold checked on the **Outcome Review Date** that defines success (for example, *"`>= 3` signed pilot clients at `>= 60%` realized gross margin within 45 days"*).

### 6. Kill or Pivot Condition
State the pre-committed stop or pivot trigger so the team does not pour extra time into a failing bet (for example, *"Kill offer if `< 2` qualified bookings occur after 15 outreach conversations, or pivot pricing immediately if average delivery exceeds `20 hours`"*).

---

## Evidence and Assumptions

### Verified Facts
- `[Fact 1 — cite committed file, historical baseline in finance/README.md, or verified external record]`
- `[Fact 2]`

### Unverified Assumptions & Validation Plan
- **`[A1]`**: `[What we believe to be true but have not proven]` — *Tested by*: `[How/when this pilot falsifies or confirms A1]`
- **`[A2]`**: `[Second key assumption]` — *Tested by*: `[Metric observed during execution]`

---

## Rejected Alternatives

1. **Alternative A — `[Name]`**: `[Why rejected — trade-off, margin violation, or conflict with OBJECTIVES.md non-goals]`
2. **Alternative B — `[Name]`**: `[Why rejected]`

---

## Independent Review

*(Completed in separate fresh session(s) — maximum **one** structured challenge/revision round.)*

### Finance Auditor Review
- **Session Date**: `YYYY-MM-DD`
- **Verdict**: `PASS` | `CHALLENGE` | `VETO`
- **Verified Math & Baselines**: `[Independent calculation of gross margin, hours, and budget impact]`
- **Findings / Required Changes**: `[Specific items requiring revision or human risk acceptance]`

### Devil's Advocate Review
- **Session Date**: `YYYY-MM-DD`
- **Verdict**: `PASS` | `CHALLENGE` | `VETO`
- **Pre-Mortem & Opportunity Cost**: `[Most likely failure mode 60 days from now and what higher-value work this displaces]`
- **Findings / Required Changes**: `[Specific scope guardrails or kill-trigger adjustments]`

### Driver Single-Round Consolidated Revision *(only if `CHALLENGE` issued)*
- **Revision Date**: `YYYY-MM-DD`
- **Changes Applied to Card**: `[Bullet list of exact required changes applied to fields 1–6 above, or concise rebuttal for human adjudication]`

---

## Human Decision

- **Decision**: `Approved` | `Approved with modifications` | `Rejected` | `Veto Overridden`
- **Decided By**: `[Human Owner Name]`
- **Date**: `YYYY-MM-DD`
- **Written Risk Acceptance** *(mandatory for `Critical` tier and any `VETO` override)*: `[Explicit downside accepted and why]`
- **Conditions & Notes**: `[Binding constraints for execution]`

---

## Delayed Outcome Review *(Completed on or after Outcome Review Date)*

- **Review Date**: `YYYY-MM-DD`
- **Reviewed By**: `[Human Owner Name]`
- **Actual Result**: `[Observed numbers against Field 4 caps and Field 5 success criteria]`
- **Variance vs Assumptions**:
  - `[A1]`: `Confirmed` | `Refuted` | `Partially confirmed` — `[Brief evidence]`
  - `[A2]`: `Confirmed` | `Refuted` | `Partially confirmed` — `[Brief evidence]`
- **Lessons Learned & Persistent Updates**:
  - `[Changes committed to SNAPSHOT.md, finance/README.md, or role CHARTER.md]`
  - `[Follow-up or superseding Decision Card ID, if any]`
