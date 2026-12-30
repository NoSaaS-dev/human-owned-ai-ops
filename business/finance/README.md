# Financial Baselines and Audit Rules

> **[SYNTHETIC EXAMPLE — Northstar Relay Ltd.]**
> Level 1 domain reference loaded by [Finance Auditor](../roles/finance-auditor/CHARTER.md), [Strategist](../roles/strategist/CHARTER.md), and [Production Director](../roles/production-director/CHARTER.md) whenever pricing, spend, capacity cost, or ROI is evaluated.

> **Security boundary**: Store only aggregated cost rates, margin thresholds, and budget caps in Git. Raw bank statements, payroll ledgers, tax documents, and client invoices belong in your accounting system, never in this repository.

---

## 1. Standard Internal Cost Accounting

To prevent hidden margin subsidies (treating founder sales closes or senior engineering reviews as "free"), every fixed-fee offer, internal campaign, or pilot must cost **every contributing internal role's hours once** at our fully loaded hourly rates:

| Resource Category | Standard Internal Cost Rate | Accounting Rule |
|---|---|---|
| **Engineering, Delivery & Founder Deal-Close Labor** (Marcus, Priya, Tomas, Elena) | **`$100 / hour`** | Count all per-client hours across every role once (build + architecture sign-off + order close + handover) |
| **Content & Operations Labor** (Hannah, general ops prep) | **`$75 / hour`** | Used when evaluating campaign/video TCO vs external contractors |
| **Post-Delivery Handover Reserve** | **`>= 20%` of build/close hours** | Mandatory on all fixed-fee services unless empirical actuals in Section 2 justify a specific capped figure (added after `DEC-2026-002`) |
| **Payment Processing / Billing Fee** | **`2.9%` on card / `$0` on ACH** | Use **`1.5%` blended fee** (`Net Revenue = 0.985 * Gross Price`) whenever payment mix is unspecified |

### Direct vs Program-Allocated Gross Margin Formulas

Keep **per-unit direct economics** distinct from **program-allocated economics** (and separate **budget caps** from **actual spent** cash):

```text
Net Revenue                = Gross Price * (1 - Payment Fee Rate)   [0.985 * Gross Price at 1.5% blended fee]
Direct Cost per Unit       = (All-Role Build/Close Hours + Handover Reserve Hours) * Hourly Rate + Direct Per-Unit Tooling/Cloud Spend
Direct Gross Margin        = (Net Revenue - Direct Cost per Unit) / Net Revenue

Program Allocated Cost     = Direct Cost per Unit + (One-Time Packaging Labor + Shared Pilot Tooling Spend) / Sample Size
Program Allocated Margin   = (Net Revenue - Program Allocated Cost) / Net Revenue
```

*(Note: When modeling a new proposal before launch, compute worst-case standalone margin assuming **100% of the proposed direct tooling cap** is spent, alongside labor-only margin. When reviewing actuals, divide shared costs by the stated completed or signed sample size and report both.)*

### Policy Floors and Non-Subsidy Rule

- **`>= 60.0%` Standalone Direct Gross Margin**: Required on **every individual commercial service, discounted bundle leg, or retainer**. Never use blended multi-deal margin to excuse pricing an individual service or follow-on setup below `60.0%` (for example, at `$4,500` -> `$4,432.50` net, `$0` non-labor cost permits at most **`17.73 hours`** at `$100/hr`; `18.0 hours` yields `59.39%` and fails the floor).
- **`45.0% <= Direct Gross Margin < 60.0%`**: Mandatory **`CHALLENGE`** — requires scope reduction, lower hour cap, or price increase.
- **`Direct Gross Margin < 45.0%`**: Automatic **`VETO`** on any new proposal (escalates directly to the Human Owner). On a completed pilot review, a realized `< 45.0%` direct margin does not rewrite past review history, but triggers an **immediate stop/escalation** prohibiting renewal on the old terms.

---

## 2. Historical Delivery Actuals (Empirical Baselines as of `2026-10-14`)

Use observed actuals — not optimistic best-case estimates — when auditing new proposals:

| Activity | Initial Optimistic Estimate | Observed Actual | Sample Basis |
|---|---|---|---|
| Clean single-VPS / Docker Compose setup | `6.0 hours` | **`8.5 hours` median** | `n = 6` deployments |
| AWS/GCP Terraform + RDS HA manual setup (pre-template) | `10.0 hours` | **`13.0 hours` median** | `n = 5` Q2/Q3 deployments |
| Templated Production Setup build + HA review + close (`DEC-2026-002`) | `11.0 hours` | **`10.5 hours` mean** (`8.5h` Tomas + `1.5h` Marcus + `0.5h` Elena) | `n = 3` completed pilot setups (4th in cutover at `9.5h`) |
| Client post-cutover Slack Q&A & SSO/DNS handover (first 14 days) | `3.0 hours` | **`8.5 hours` mean** (uncapped -> `19.0h` total = `44.89%` direct margin at `$3,500`) / **`5.0–6.0h` cap** (with prerequisite gate + 14d/6h SOW cutoff) | `n = 3` completed pilot setups |
| Monthly retainer maintenance per client (`$2,500/mo`) | `8.0 hours/mo` | **`6.5 hours/mo` median** (`$650` cost -> **`73.6%`** direct margin at `1.5%` blended fee; **`74.0%`** on `$0`-fee ACH) | `n = 11` active retainer clients |
| Technical migration guide (from-scratch research + script + editing) | `10.0 hours` | **`14.0 hours` median** (`~7.5h` when reusing existing dual-write test harness) | `n = 3` from-scratch guides (`1` published in Q3 + `2` early drafts) |

---

## 3. Runway Model & Decision Tier Escalation Thresholds

### Cash Reserve and Runway Denominators

- **Operating cash reserve**: `$194,000` (hard floor: **`$153,000`**).
- **Zero-revenue gross burn (`$38,200 / month`)**: `194,000 / 38,200 =` **`5.08 months`** total (`153,000 / 38,200 =` **`4.01 months`** at floor).
- **Current net cash flow (`$40,800` trailing revenue vs `$38,200` burn)**: **`+$2,600 / month`** (cash-flow positive).
- **Stress-case net burn (`$17,000 / month` = `$38,200` gross burn minus `$21,200` contracted retainer MRR after modeled 23% churn and `$0` new setup sales)**:
  - Current stress-case runway: `194,000 / 17,000 =` **`11.41 months`**
  - Hard floor stress-case runway: `153,000 / 17,000 =` **`9.00 months`**

### Gap-Free Decision Tier Thresholds (Highest Aggregate Trigger Wins)

Classify every authorization by the **total aggregate commitment across the entire pilot, cohort, or campaign** — never divide hours or spend per client to stay in a lower tier (rules match [../decisions/README.md](../decisions/README.md) exactly; a healthy cash reserve `>= $165,000` is a required safety condition for `Routine`/`Material`, **never** an escalation trigger by itself):

| Dimension | Routine Tier (All 4 Must Hold) | Material Tier (Any Trigger Below, Zero Critical Hits) | Critical Tier (Any Single Trigger) |
|---|---|---|---|
| **Aggregate direct cash outlay** | `<= $500.00` | **Trigger**: `> $500.00` and `<= $3,000.00` | **Trigger**: `> $3,000.00` (or recurring `> $500.00 / month`) |
| **Aggregate internal team hours** | `<= 8.0 hours` | **Trigger**: `> 8.0 hours` and `<= 25.0 hours` | **Trigger**: `> 25.0 hours` (e.g., `3 clients * 15.0h = 45.0h` is **Critical**) |
| **Pricing, SLA, or contract terms** | No external offer/price pilot, SLA, or contract change | **Trigger**: Time-boxed offer/price pilot (`<= $3,000.00` cash & `<= 25.0h` aggregate) leaving permanent public pricing, permanent/penalty SLAs, and standard contracts unchanged | **Trigger**: Any permanent public price change, permanent or penalty-backed SLA/contract change, or hiring |
| **Cash reserve floor boundary** | Condition: projected reserve stays `>= $165,000` | Condition: projected reserve stays `>= $165,000` *(not a trigger on its own)* | **Trigger**: Projected outlay reduces cash reserve `< $165,000` (toward `$153,000` / `9.00 mo` floor) |

---

## 4. Infrastructure and AI Execution Sub-Budget

Monthly cap: **`$750 / month`** total:

- **Core hosting, CI runners & preview VMs**: `$200 / month` baseline (fixed VPS nodes, object storage backups).
- **AI LLM API & agent runtime spend**: `$550 / month` ceiling (`$350` Software Factory stations, `$200` ad-hoc dev & business role sessions).
- **Cost control rule**: Any automation running more often than once per hour (`cron < 60m`) must use a deterministic non-LLM script (see [../../development/stations/04-watchdog.md](../../development/stations/04-watchdog.md)).
