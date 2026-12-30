# DEC-2026-002: Productized Self-Hosted Production Setup Pricing Pilot ($3,500)

> **[SYNTHETIC EXAMPLE — Northstar Relay Ltd.]**
> Demonstrates the complete lifecycle of a **Critical-tier** commercial bet (`64.0` aggregate team hours `> 25.0h` threshold): initial Driver proposal -> two separate fresh-session Controller challenges -> single consolidated revision -> Founder approval with written risk acceptance -> 45-day outcome review exposing a unit-economics failure (`44.89%` realized direct margin vs `60.0%` floor) -> immediate `< 45%` escalation stop and replacement by `DEC-2026-003` (`$4,500`).

- **Status**: `Superseded by DEC-2026-003 (2026-10-14)`
- **Decision Tier**: `Critical` *(triggered by `64.0` aggregate committed team hours `> 25.0h` ceiling across packaging + 4 pilot clients)*
- **Date Proposed**: `2026-08-26` *(committed Draft v1 SHA inspected independently by both controllers)*
- **Proposing Role**: `Strategist`
- **Human Decision Owner**: Elena Vance (Founder & CEO)
- **Outcome Review Schedule**: `30-Day Review: 2026-09-27` · `45-Day Commercial Pilot Close: 2026-10-14` · `90-Day Retainer Conversion Check: 2026-11-26`
- **Supersedes**: `None` *(replaces ad-hoc `$175/hr` setup consulting)*
- **Superseded by**: `DEC-2026-003 (2026-10-14)` — *45-day review confirmed strong `< $5,000` buyer demand (`4/9` calls signed), but `8.5h` mean uncapped post-cutover Slack Q&A pushed mean direct labor across `n = 3` completed setups to `19.0h` (`$1,900` on `$3,447.50` net = **`44.89%` direct gross margin**, or **`39.09%`** including `$200/client` template allocation), breaching the `45.0%` escalation stop threshold. `DEC-2026-003` raises the price to `$4,500` and caps handover support at 14 calendar days / 6.0 hours.*

---

## Core Decision Card (As Amended After Single Consolidated Revision)

### 1. Expected Business Result
Replace unpredictable hourly installation consulting (`$175/hr`, averaging `$2,100` invoice size with slow scope negotiations) with a standardized, fixed-scope **"Self-Hosted Production Setup"** package at **`$3,500`** to accelerate closes and feed our `$2,500/mo` Operational Retainer pipeline (advancing Q3/Q4 standardized setup revenue).

### 2. Owner and Dependencies
- **Execution Owner**: Tomas Lindqvist (Delivery & Client Ops Lead)
- **All-Role Per-Client Capacity Breakdown** *(counted once per client across all roles)*:
  - Elena Vance: `0.5 hours` fixed-scope order form close
  - Marcus Chen: `1.5 hours` HA architecture review (stays within Marcus's `8.0h/wk` non-core ceiling)
  - Tomas Lindqvist: `9.0 hours` Terraform build & cutover + `3.0 hours` post-cutover handover reserve (`12.0 hours` Tomas total; max **2 concurrent setups** per `SNAPSHOT.md`)
- **External Prerequisites** *(added after Devil's Advocate challenge)*: Client must complete the **5-item Infrastructure Prerequisite Checklist** (VPC/VM provisioned, PostgreSQL credentials, domain DNS delegation, TLS email, outbound SMTP/webhook test endpoint) **before** the delivery clock starts; stalls `> 10 business days` pause delivery.

### 3. Deadline
- **Offer Page & Order Form Live**: `2026-08-31`
- **45-Day Pilot Window End**: `2026-10-14` (hard cap: first **4 signed clients**)

### 4. Money and Time Cap
- **Aggregate Direct Cash Spend Cap**: `$150.00` (ephemeral cloud test VMs for Terraform module dry-runs; `$0` paid ads)
- **Per-Client All-Role Labor Cap** *(amended after Finance Auditor challenge)*: **`14.0 hours` total** (`0.5h` Elena + `1.5h` Marcus + `9.0h` Tomas build + `3.0h` Tomas handover reserve = `$1,400.00` direct labor on `$3,447.50` net revenue = **`59.39%` planned direct gross margin** before VM spend; `58.30%` if `$37.50/client` full cash cap is spent)
- **Aggregate Program Labor Commitment**: **`64.0 hours` total** (`8.0h` one-time Terraform packaging = `$800` + `4 clients * 14.0h = 56.0h` = `$6,400` total internal labor envelope -> classifies card as **`Critical`**)

### 5. Measurable Success Criterion
By `2026-10-14`:
1. Close **`>= 3` fixed-scope Production Setups** out of inbound discovery calls (`>= 33.0%` conversion).
2. Realize **`<= 14.0` mean direct internal hours per completed client** across all roles (`>= 59.39%` pilot exception floor; target `<= 13.5h` = `60.84%` to meet standard `60.0%` policy without raising price).
3. Convert **`>= 50.0%`** of completed pilot clients onto `$2,500/mo` Operational Retainers within 30 days of cutover (verified fully at 90-day check `2026-11-26`).

### 6. Kill or Pivot Condition
- **Kill productized offer**: If `< 2` setups close out of 10 qualified discovery calls due to price resistance, revert to diagnostic-first scoping.
- **Single binding upward price pivot**: If `>= 3` setups close *but* **mean completed direct delivery across all roles exceeds `14.0 hours` per client (`< 59.39%` direct gross margin)**, halt `$3,500` pricing immediately after the 4-client pilot cap and escalate a permanent **`$4,500`** package with a strict handover hour/day cutoff (`Critical` tier).

---

## Evidence and Assumptions

### Verified Facts
- In Q2–Q3, 7 organizations asked for commercial deployment help; hourly scoping averaged 11 days from first call to signed SOW (`finance/README.md` / CRM log).
- Median clean AWS/GCP Terraform + RDS HA deployment takes `13.0 hours` when prerequisites are ready (`finance/README.md` historical baseline).
- Existing retainer direct gross margin is `73.6%` at `1.5%` blended payment fee (`74.0%` on `$0`-fee ACH; `$2,500/mo` at `6.5h/mo` median load), making Setup-to-Retainer conversion high-leverage.

### Unverified Assumptions & Validation Plan
- **`[A1]`**: Engineering VPs can approve a `$3,500` fixed-scope vendor invoice on discretionary budget without legal redlines — *Tested by*: Time-to-close and procurement pushback across pilot discovery calls.
- **`[A2]`**: Standardized Terraform templates plus an upfront checklist will keep post-cutover client Q&A at or under `3.0 hours` per client (`<= 14.0h` all-role total) — *Tested by*: Logging exact build/close hours vs post-cutover Slack/call hours per client for 14 days post-launch.

---

## Rejected Alternatives

1. **Keep `$175/hr` Time-and-Materials consulting**: Rejected because buyers hesitate without a hard cap, scoping wastes founder hours, and fast automation improvements shrink our own revenue instead of improving margin.
2. **Launch a hosted multi-tenant SaaS tier at `$499/mo`**: Rejected because it directly violates `SNAPSHOT.md` / `OBJECTIVES.md` non-goals (puts a 6-person team on `24/7` multi-tenant pager duty and undermines our data-ownership positioning).
3. **Price pilot initially at `$6,000`**: Rejected for the first 45-day test because Elena wanted empirical proof of discretionary `< $5,000` corporate-card close speed before testing higher price tiers.

---

## Independent Review

### Finance Auditor Review (Separate Fresh Session 2 on Draft v1 SHA)
- **Session Date**: `2026-08-27`
- **Verdict**: `CHALLENGE`
- **Verified Math & Baselines**:
  - Draft v1 classified the card as `Material` and budgeted `11.0 hours` per setup (`0.5h` Elena + `1.5h` Marcus + `9.0h` Tomas build = `$1,100` on `$3,447.50` net revenue = `68.09%` projected direct margin).
  - **Defect 1 (Tier misclassification)**: `8.0h` packaging + `4 * 11.0h = 52.0h` aggregate commitment (`64.0h` once a `3.0h` handover reserve is included) exceeds the `25.0h` `Critical` threshold in `finance/README.md`.
  - **Defect 2 (Missing handover reserve & margin risk)**: `finance/README.md` shows `13.0h` historical median for manual cloud HA deployments, and Draft v1 budgeted **`0.0 hours`** for post-cutover Slack onboarding. At `13.0h` build/close + `4.0h` handover (`17.0h` = `$1,700`), standalone direct margin drops to **`50.69%`** (`9.31` points below `60.0%`), and adding `$200/client` template allocation (`$1,900` total) drops allocated margin to **`44.89%`** (below the `45.0%` `VETO` floor). Even with templated `11.0h` build/close + `3.0h` handover (`14.0h` = `$1,400`), direct margin is **`59.39%`** (`13.79h` is the exact `60.0%` limit at `$0` VM spend).
- **Required Changes**:
  1. Reclassify card as **`Critical`** (requiring both independent controllers, written founder risk acceptance, and 30/90-day review dates).
  2. Add an explicit `>= 3.0h` post-cutover handover reserve and bind Field 6 to an automatic upward price pivot to **`$4,500`** if mean completed direct hours exceed **`14.0h`** (unless price is raised to `$4,500` immediately).

### Devil's Advocate Review (Separate Fresh Session 3 on Draft v1 SHA)
- **Session Date**: `2026-08-27`
- **Verdict**: `CHALLENGE`
- **Pre-Mortem & Opportunity Cost**:
  - *60-day failure scenario*: We sell 4 setups quickly, but Client A takes 3 weeks to get IT approval for DNS records and Client B asks Tomas to debug their internal firewall rules over Slack for two weeks. Four projects stretch across 6 calendar weeks simultaneously, violating Tomas's 2-concurrent-project cap and pulling Marcus away from RelayForm `v1.8` core engineering.
- **Required Changes**:
  1. Gate project kickoff behind a mandatory **Infrastructure Prerequisite Checklist** completed *before* scheduling Tomas's build window.
  2. Add a 10-business-day pause/reschedule clause for stalled client IT dependencies and explicitly exclude debugging client downstream microservice code.

### Driver Single-Round Consolidated Revision (Strategist)
- **Revision Date**: `2026-08-27`
- **Changes Applied to Card**:
  1. Reclassified card as **`Critical`** (`64.0h` aggregate cap) and added `30-Day` (`2026-09-27`) and `90-Day` (`2026-11-26`) review dates alongside the `45-Day` (`2026-10-14`) commercial close.
  2. Adopted Devil's Advocate prerequisite gate, 10-day IT stall pause clause, and downstream app-debugging exclusion in Field 2.
  3. Added `3.0h` post-cutover reserve (`14.0h` all-role per-client cap = `59.39%` planned direct margin) and unified Field 6 around a single binding pivot trigger: **mean completed direct hours `> 14.0h` triggers immediate post-pilot reset to `$4,500`**. Requested written founder risk acceptance for the `0.61`-point pilot margin gap on 4 clients to test `< $5,000` card close speed (`[A1]`).

---

## Human Decision

- **Decision**: `Approved with modifications`
- **Decided By**: Elena Vance (Founder & CEO)
- **Date**: `2026-08-28`
- **Written Risk Acceptance (`Critical` Tier)**: *Accepting the modeled `59.39%` direct margin (`58.30%` at full `$150` VM cap) — and up to `~$2,000` margin opportunity cost if handover runs over `3.0h` across 4 capped clients — solely to obtain fast empirical proof of `< $5,000` discretionary close velocity (`[A1]`).*
- **Conditions & Notes**: Hard cap of **4 signed pilot clients** through `2026-10-14`. All roles (Elena, Marcus, Tomas) must log build/close hours separately from post-cutover Slack/handover hours. If mean completed direct hours exceed **`14.0 hours`**, `$3,500` pricing stops immediately after Client #4.

---

## Delayed Outcome Review (45-Day Commercial Close on 2026-10-14)

*(Note: 30-day interim check on `2026-09-27` flagged early post-cutover Slack drift on Clients #1–#2; 90-day cohort retainer retention check remains scheduled for `2026-11-26`.)*

- **Review Date**: `2026-10-14`
- **Reviewed By**: Elena Vance (with all-role time logs & fresh Finance Auditor verification)
- **Actual Result**:
  - **Commercial demand**: Closed **4 of 9** discovery calls (`44.4%` conversion vs `>= 33.0%` target; `$14,000` gross bookings). Median time-to-close fell from `11.0 days` to **`3.5 days`** (3 paid via corporate card/ACH with zero legal redlines).
  - **Cohort completion & retainer conversion**:
    - **Completed sample (`n = 3` fully closed deliveries — build + 14-day post-cutover window finished)**: **2 of 3** signed `$2,500/mo` Operational Retainers (`66.7%` vs `>= 50.0%` target).
    - **In-flight (`1` client — Paused & Bounded Completion Authorization)**: Client #4 (*Kestrel Health*) is **paused** pre-handover at **`9.5h / 14.0h`** (48h into the 10-business-day IT stall pause awaiting client DNS delegation for `webhooks.kestrel.example`; zero further engineering hours may be spent while paused).
  - **Aggregate Program Hours Overrun & Human Disposition (`74.5h` actual vs `64.0h` original cap)**:
    - Cumulative hours spent as of `2026-10-14` reached **`8.0h` (packaging) + `3 * 19.0h` (`57.0h` across 3 completed setups) + `9.5h` (Client #4 in-flight) = `74.5 hours`**, exceeding the original `64.0-hour` aggregate program cap in Field 4 by **`+10.5 hours`** (driven entirely by `3 * 5.5h = 16.5h` excess uncapped Slack Q&A on Clients #1–#3).
    - **Human Owner action (Elena Vance, `2026-10-14`)**: Original `64.0h` cap in Field 4 is preserved unaltered as historical record. No new `$3,500` orders may be signed. For already-contracted Client #4 (*Kestrel Health*), work remains **frozen until DNS delegates**; once DNS unblocks, Elena authorized at most **`+4.5 hours`** (`<= 1.0h` final cutover + `<= 3.5h` strictly time-boxed 14-day handover, keeping Client #4 within its `14.0h` per-client ceiling and capping final closed pilot program labor at `79.0h`).
  - **Realized delivery hours & margin (`n = 3` completed setups — Breached `60.0%` Floor and `45.0%` Escalation Threshold)**:
    - All-role build, HA review & close averaged **`10.5 hours`** (`0.5h` Elena + `1.5h` Marcus + `8.5h` Tomas — `2.5h` faster than historical `13.0h` manual cloud setups).
    - Uncapped post-cutover client Slack Q&A averaged **`8.5 hours`** (Tomas), bringing **mean direct labor to `19.0 hours` (`$1,900.00`) per completed client**.
    - Shared pilot spend: `$800.00` one-time packaging (`8.0h` / 4 signed clients = `$200.00/client`) + **`$90.00` actual dry-run VM spend** against the `$150.00` cash cap (`$22.50/client` across 4 signed clients).
    - **Realized Direct Gross Margin (labor only)**: `(3,447.50 - 1,900.00) / 3,447.50 =` **`44.89%`** (**`44.23%`** including `$22.50/client` actual VM spend: `(3,447.50 - 1,922.50) / 3,447.50`).
    - **Program-Allocated Margin (`$1,900 + $200` packaging allocation = `$2,100.00`)**: `(3,447.50 - 2,100.00) / 3,447.50 =` **`39.09%`** (**`38.43%`** including `$22.50/client` VM spend).
    - **Escalation action on `< 45.0%` reading**: Because `44.89%` (`44.23%` with VM spend) fell below the `45.0%` `VETO` threshold in `finance/README.md`, renewal of `$3,500` pricing was **halted immediately** (historical `2026-08-27` review verdicts and the `64.0h` Field 4 cap remain untouched; the `< 45.0%` actual and `74.5h` aggregate overrun triggered mandatory `Critical` replacement `DEC-2026-003`).
- **Variance vs Assumptions**:
  - **`[A1]` (`< $5k` discretionary close speed)**: **Confirmed** — fixed-scope pricing cut sales cycle by `68%` and eliminated hourly haggling.
  - **`[A2]` (`<= 3.0h` post-cutover Q&A)**: **Refuted** — even when infrastructure deployed cleanly in `10.5h`, client application engineers asked dozens of ad-hoc questions in shared Slack channels about retry policies, HMAC verification snippets, and Prometheus alert routing because the pilot SOW lacked an explicit handover hour/day cutoff.
- **Lessons Learned & Persistent Updates (`2026-10-14`)**:
  1. **Executed Binding Pivot -> `DEC-2026-003` (`Critical`, Accepted `2026-10-14`)**: Raised Self-Hosted Production Setup price to **`$4,500`** (`$4,432.50` net; still `< $5,000` discretionary card limit) and added a contractual **14-calendar-day / 6.0-hour Handover Window** with a **`17.5-hour` hard internal all-role labor cap** (`16.0h` target: `10.5h` build/review/close + `5.5h` expected handover = `$1,600` -> **`63.90%` direct margin**; `60.52%` at `17.5h` hard cap; 30d review `2026-11-13`, 90d review `2027-01-12` — see registry in [README.md](README.md)).
  2. **Updated `company/SNAPSHOT.md`, `company/OBJECTIVES.md`, and `finance/README.md`**: Recorded `$4,500` active package price, `44.9%` pilot baseline, and `8.5h` uncapped vs `5.0–6.0h` capped handover baseline.
  3. **Patched `roles/finance-auditor/CHARTER.md`** *(see [../../EVOLUTION.md](../../EVOLUTION.md))*: Added 3-line permanent check requiring `>= 20%` post-delivery handover reserve on every fixed-fee service proposal before issuing `PASS`.
