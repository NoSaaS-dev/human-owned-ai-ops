# Example 1 — Evaluating a New Consulting Service

> **[SYNTHETIC EXAMPLE — Northstar Relay Ltd. — Baseline `2026-10-14` (`Challenged`) + Simulated Post-Baseline Lifecycle (`2026-10-15..2026-12-02`)]**
> Shows how a founder tests a commercial consulting service idea using progressive context loading, an aggregate-scoped Decision Card (`DEC-2026-005`), separate fresh-session controller audits, and a simulated 45-day outcome review.

---

## 1. Initial Request (`2026-10-14`)

Three regulated B2B prospects (two fintechs, one digital health team) asked during discovery calls whether Northstar Relay could review their existing webhook ingestion pipelines for payload retention, signature verification, and audit-trail gaps ahead of their upcoming SOC 2 Type II audits.

Founder Elena Vance asks on `2026-10-14`:
> *"Should we launch a fixed-price `$4,000` 'SOC 2 Webhook Pipeline Audit' consulting offer in Q4 to monetize regulated leads and convert them into `$4,500` Production Setups and `$2,500/mo` Retainers?"*

---

## 2. Selected Role or Station

- **Proposing Driver (Session 1)**: [Strategist](../business/roles/strategist/CHARTER.md) — offer structure, ICP fit, pricing, and kill criteria.
- **Independent Controllers (Sessions 2 & 3 — two separate fresh sessions on the same committed Draft v1 SHA)**:
  - **Session 2 — [Finance Auditor](../business/roles/finance-auditor/CHARTER.md)**: aggregate tier check (`decisions/README.md`), all-role delivery hours, `>= 20%` handover reserve, worst-case tooling cap, and standalone `>= 60.0%` non-subsidy margin floor.
  - **Session 3 — [Devil's Advocate](../business/roles/devils-advocate/CHARTER.md)**: legal/compliance liability check against [../business/comms/README.md](../business/comms/README.md) and Marcus's non-core engineering bottleneck.

---

## 3. Files Loaded

### Session 1 (Strategist)
- **Level 0**: `AGENTS.md`, `INDEX.md`, `business/company/SNAPSHOT.md`, `business/company/OBJECTIVES.md`, `business/roles/strategist/CHARTER.md`, `business/roles/strategist/STATE.md`
- **Level 1**: `business/decisions/README.md`, `business/decisions/TEMPLATE.md`, `business/finance/README.md`, `business/comms/README.md`
- **Level 2**: `business/decisions/EXAMPLE-pricing-pilot.md` (loaded solely to avoid repeating the uncapped post-delivery Q&A mistake from `DEC-2026-002`)

### Session 2 (Finance Auditor) & Session 3 (Devil's Advocate)
- **Session 2**: `AGENTS.md`, `INDEX.md`, `SNAPSHOT.md`, `OBJECTIVES.md`, `finance/README.md`, `decisions/README.md`, `finance-auditor/CHARTER.md`, `finance-auditor/STATE.md`, and committed Draft v1 of `DEC-2026-005`.
- **Session 3**: `AGENTS.md`, `INDEX.md`, `SNAPSHOT.md`, `OBJECTIVES.md`, `decisions/README.md`, `comms/README.md`, `production-director/STATE.md`, `devils-advocate/CHARTER.md`, `devils-advocate/STATE.md`, and the same committed Draft v1 SHA of `DEC-2026-005`.

---

## 4. Information Intentionally Excluded

- **All `development/` and `integrations/` files**: Irrelevant to commercial offer evaluation.
- **`relations-director/STATE.md` and campaign briefs**: Stopped at Level 1 stopping rule (no campaign spend requested).
- **Session 1 transcript and peer controller review**: Withheld so neither controller inherited Strategist optimism or anchored on the other controller's draft verdict.

---

## 5. Proposed Output (Committed Draft v1 Summary — `DEC-2026-005`)

In Draft v1, the Strategist proposed a 3-client pilot (initially mislabeled `Material` by counting `14.0h` per client instead of aggregate hours):

- **1. Expected business result**: Close 3 paid diagnostic engagements (`$12,000.00` gross / `$11,820.00` net) in Q4 and convert at least 2 into `$4,500` Production Setups (`O1` + `O3`).
- **2. Owner and dependencies**: Tomas Lindqvist leads intake & report drafting (`9.5h/client`); Marcus Chen reviews architecture findings (`2.0h/client`); Elena closes (`0.5h/client`). Read-only client config export required 48h prior to kickoff.
- **3. Deadline**: Offer sheet ready `2026-10-18`; 45-day pilot window closes `2026-12-02`.
- **4. Money and time cap (Draft v1)**: `$150.00` direct sandbox tooling cap across 3 clients (`$50.00/client`, omitted from per-deal margin math in Draft v1); `14.0 hours` per client (`12.0h` build/close + `2.0h` readout call = `$1,400.00` internal labor cost/client).
- **5. Measurable success criterion**: `>= 3` assessments sold by `2026-12-02`, `>= 60.0%` realized standalone direct gross margin, and `>= 1` conversion into a Production Setup or Retainer within 30 days of readout.
- **6. Kill or pivot condition**: Kill offer if `< 2` prospects buy out of 8 qualified regulated leads, or if mean all-role delivery exceeds `15.0 hours` per client.
- **Key assumptions**: `[A1]` Regulated VPs will buy a standalone `$4,000` technical diagnostic; `[A2]` Offering a `$1,500` (or `$500`) discount credit toward a subsequent `$4,500` Production Setup preserves `>= 60.0%` margin.

---

## 6. Independent Controller Challenge & Baseline Status (`2026-10-14`)

### Independent Controller Findings (Separate Fresh Sessions on `2026-10-14`)

1. **Session 2 — Finance Auditor Verdict: `CHALLENGE`**:
   - **Defect 1 (Aggregate Tier Escalation)**: `3 clients * 15.0h = 45.0h` aggregate commitment exceeds `25.0 hours` (`decisions/README.md`). Tier must be escalated from `Material` to **`Critical`**.
   - **Defect 2 (20% Handover Reserve & Worst-Case Tooling Cap)**: `12.0h` build/close + `2.0h` readout (`16.7%` reserve) violates the `>= 20%` handover reserve rule (`12.0h * 0.20 = 2.4h` minimum). Including `3.0h` (`25%`) capped follow-up Q&A (`15.0h` all-role labor = `$1,500.00`) **plus worst-case `$50.00/client` disposable sandbox cap (`$150.00` aggregate cap across 3 clients)** yields **`$1,550.00` worst-case direct cost** on **`$3,940.00` net revenue** (`$4,000 * 0.985`):
     - `($3,940.00 - $1,550.00) / $3,940.00` = **`60.66%` standalone direct gross margin** (`>= 60.0%` floor).
   - **Defect 3 (Standalone Non-Subsidy Violation on Follow-On Discount)**: Under `finance/README.md` Section 3, **every service must clear `>= 60.0%` standalone direct margin without blended cross-deal subsidies**. A `$1,500` discount reduces `$4,500` Setup to `$3,000` gross (`$2,955.00` net vs `$1,600.00` cost = **`45.85%`**), and even a `$500` discount (`$4,000` gross / `$3,940.00` net vs `$1,600.00` cost = **`59.39% < 60.0%`**) breaches the `60.0%` floor! **Required fix**: Set follow-on Setup discount to **`$0`** (instead, include the completed prerequisite readiness checklist inside the assessment deliverable so follow-on `$4,500` Setups kick off immediately at full `63.90%` standalone margin).

2. **Session 3 — Devil's Advocate Verdict: `CHALLENGE`**:
   - **Compliance liability risk (`comms/README.md`)**: Naming the offer *"SOC 2 Webhook Pipeline Audit"* implies licensed CPA attestation (`comms/README.md` automatic `VETO` boundary if unmitigated). **Required fix**: Rename to **"Technical Webhook Evidence Readiness Assessment"** and add a mandatory SOW clause stating Northstar is an engineering consultancy, not a CPA firm, and provides zero formal SOC 2 certification.
   - **Capacity check (`production-director/STATE.md`)**: Marcus + Priya sit at `14.5h / 20.0h` non-core weekly hours (`5.5h` buffer). Cap concurrent assessments to **1 per week** (`<= 2.0h/wk` Marcus).

### Consolidated Single-Round Revision (Baseline Status on `2026-10-14`: `Challenged`)

- On `2026-10-14`, Strategist committed Draft v2 incorporating all required fixes in one pass (`Critical` tier, renamed offer, `15.0h` all-role cap + `$50/client` / `$150` aggregate sandbox cap = `60.66%` worst-case standalone margin, **`$0` Setup discount**, non-CPA SOW clause, 1/week concurrency cap).
- **Committed repository baseline (`2026-10-14 18:00 UTC`)**: `DEC-2026-005` sits in status **`Challenged`** in `decisions/README.md`, `cockpit/example-dashboard.md`, and role `STATE.md` files, awaiting Elena's human decision.

---

## 7. Simulated Post-Baseline Approval & Knowledge Updates (`2026-10-15` Projection)

*(Illustrative continuation showing how the repository updates once Elena adjudicates the `Challenged` card the following morning; on the `2026-10-14` repository baseline, `DEC-2026-005` remains `Challenged`.)*

- **Human Owner (Elena Vance — `2026-10-15`)**:
  - **Decision**: `Approved with modifications`, capped at 3 pilot clients (`45.0h` / `$150.00` aggregate caps; **`$0` follow-on Setup discount**).
  - **Execution & Review Owner**: Tomas Lindqvist (Delivery & Client Ops Lead), reporting actual per-client build vs readout/Q&A hours to Elena Vance.
  - **Written Risk Acceptance (`Critical` Tier)**: *"Accepting the commercial risk that offering `$0` discount credit toward a subsequent `$4,500` Production Setup may reduce assessment-to-setup conversion below our `2/3` target, and the operational risk that enforcing the `3.0h` post-readout Q&A cutoff (`15.0h` all-role cap) requires firm scope discipline from Tomas."*
  - **Mandatory `Critical` Outcome Review Schedule**: **30-day review `2026-11-14`** and **90-day review `2027-01-13`** *(with the **45-day commercial pilot window close `2026-12-02`** tracked separately as the pilot sales cutoff)*.
- **Git closeout on `main`**:
  - Moves `DEC-2026-005` in `business/decisions/README.md` from `Challenged` (`$150` pending) to `Accepted` (`$150` committed).
  - Updates `strategist/STATE.md`, `finance-auditor/STATE.md`, and `devils-advocate/STATE.md` (`<= 15` changed lines each).

---

## 8. Simulated 45-Day Outcome Evaluation (`2026-12-02` Projection)

- **Simulated actuals**: Sold **3 of 6** pitched assessments (`$12,000.00` gross / `$11,820.00` net). Delivery averaged **`14.0 hours`** all-role (`11.3h` build/close + `2.7h` readout & 1 capped Q&A call = `$1,400.00` labor) plus `$35.00` actual sandbox spend = **`$1,435.00/client`** (`($3,940.00 - $1,435.00) / $3,940.00` = **`63.58%` realized standalone direct gross margin**). Two clients purchased full-price **`$4,500` Production Setups** within 14 days (`63.90%` standalone Setup margin, zero discount), and one signed a `$2,500/mo` Retainer.
- **Simulated persistent update**: Promotes `$4,000` *Technical Webhook Evidence Readiness Assessment* into `SNAPSHOT.md` and logs the `14.0h` empirical baseline in `finance/README.md`.
