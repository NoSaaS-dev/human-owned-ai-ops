# Decision Management System

Business decisions fail quietly when assumptions are forgotten, downsides are uncapped, or nobody checks actual outcomes 60 days later.

This directory stores **Decision Cards**: compact, human-owned records that capture *what* we expect to happen, *what* it can cost, *how* independent controllers challenged it, *what* the human owner decided, and *what actually happened*.

---

## Domain Index & Active Decision Registry (Level 1 — Baseline `2026-10-14`)

- **[TEMPLATE.md](TEMPLATE.md)** — Blank six-field Decision Card template (with aggregate commitment check and 30/90-day `Critical` review schedule)
- **[EXAMPLE-pricing-pilot.md](EXAMPLE-pricing-pilot.md)** — Complete committed Decision Card (`DEC-2026-002`) demonstrating initial proposal, separate fresh controller challenges, written human risk acceptance, 45-day outcome review (`44.89%` realized direct margin), and superseding transition to `DEC-2026-003`

### Synthetic Decision Register (As of `2026-10-14`)

Keep an active index of current, pending, and recently superseded commitments here so any fresh session can check resource collisions and active pricing policy without scanning historical archives. *(In this starter, `DEC-2026-002` is committed in full at [EXAMPLE-pricing-pilot.md](EXAMPLE-pricing-pilot.md); the remaining rows below are **synthetic registry summaries** — with full walkthroughs in `examples/` where linked — rather than separate standalone card files.)*

| ID | Title & Scope | Tier | Status (`2026-10-14`) | Aggregate Caps (Cash / Hours) | Review Schedule & Owner | Source in Starter |
|---|---|---|---|---|---|---|
| `DEC-2026-001` | Q2 Custom Migration Package (`$3,000`) | `Critical` | `Outcome Reviewed` (`41.2%` direct margin; retired) | `$0` / `48.0h` (`3` clients) | Closed `2026-07-15` (Elena) | Summary in [../../EVOLUTION.md](../../EVOLUTION.md) |
| `DEC-2026-002` | Self-Hosted Production Setup Pilot (`$3,500`, max 4 clients) | `Critical` (`64.0h` agg) | `Superseded by DEC-2026-003 (2026-10-14)` | `$150` cap (`$90` spent) / `64.0h` cap | Reviewed `2026-10-14` (`44.89%` direct margin, `n=3` closed; 90d retainer check `2026-11-26`) | Full card: [EXAMPLE-pricing-pilot.md](EXAMPLE-pricing-pilot.md) |
| `DEC-2026-003` | Permanent Production Setup Pricing (`$4,500`) & 14d/6h Handover Cap | `Critical` (permanent price/SLA) | **`Accepted (2026-10-14)` — Active Policy** | `$0` new cash / `<= 17.5h` hard cap per setup (`16.0h` target = `63.90%` margin) | **30d**: `2026-11-13` · **90d**: `2027-01-12` (Owner: Tomas / Elena) | Registry record below + [EXAMPLE-pricing-pilot.md](EXAMPLE-pricing-pilot.md) |
| `DEC-2026-005` | Technical Webhook Evidence Readiness Assessment Pilot (`$4,000`, 3 clients) | `Critical` (`45.0h` agg) | **`Challenged (2026-10-14)` — Pending Human Decision** | `$150` cap (`$0` spent) / `45.0h` (`3 * 15.0h`; `$0` Setup discount) | Pending Elena sign-off *(post-baseline epilogue in walkthrough)* | Walkthrough: [../../examples/business-decision.md](../../examples/business-decision.md) |
| `DEC-2026-006` | *"Own Your Webhook Queue"* Migration Campaign | `Material` (`20.0h` agg) | `Accepted (2026-10-08)` — Active | `$1,200` cap (`$420` spent MTD) / `20.0h` (`18h` Hannah, `2h` Marcus) | **45d review**: `2026-12-10` (Owner: Hannah) | Walkthrough: [../../examples/marketing-campaign.md](../../examples/marketing-campaign.md) |
| `DEC-2026-007` | Single-VPS `$12/mo` Educational Benchmark Video #1 | `Material` (`14.0h` agg) | `Accepted (2026-10-06)` — Active | `$180` cap (`$180` spent) / `14.0h` (`9.5h` Hannah, `4.5h` Marcus) | **45d review**: `2026-12-08` (Owner: Hannah) | Walkthrough: [../../examples/video-production.md](../../examples/video-production.md) |

#### Authoritative Summary Record — `DEC-2026-003` (Active Setup Policy as of `2026-10-14`)
- **Supersedes**: `DEC-2026-002` (`2026-10-14`) — Pilot proved strong `< $5,000` buyer demand (`4/9` calls signed), but `19.0h` mean direct delivery across `n = 3` completed setups (`10.5h` build/review/close + `8.5h` uncapped Slack Q&A) dropped realized direct gross margin to **`44.89%`** (`39.09%` with template allocation), breaching the `45.0%` escalation stop threshold.
- **Approved Terms (`2026-10-14`)**: Fixed fee raised to **`$4,500`** (`$4,432.50` net at `1.5%` blended fee); mandatory upfront 5-item Infrastructure Prerequisite Checklist; explicit **14-calendar-day / 6.0-hour post-cutover handover cap** (excess support requires the `$2,500/mo` Retainer); hard internal labor ceiling **`17.5 hours`** across all roles (`16.0h` target = `63.90%` direct margin; `17.5h` cap = `60.52%`; `17.73h` exact `60.0%` limit).
- **Controller Verdicts & Human Risk Acceptance (`2026-10-14`)**: Finance Auditor `PASS`; Devil's Advocate `PASS`. Approved by **Elena Vance** with written risk acceptance: *"Accepting risk that `$4,500` may reduce discovery close rate from `44.4%` toward `>= 30%`; Tomas tracks handover cutoff compliance for 30-day review on `2026-11-13` and 90-day review on `2027-01-12`."*

---

## The Six-Field Decision Card

Every Decision Card centers on six non-negotiable fields:

1. **Expected business result** — Concrete commercial or operational change we expect (not an activity like *"write blog posts"*).
2. **Owner and dependencies** — One accountable human owner plus specific team capacities or client prerequisites required.
3. **Deadline** — Exact date when delivery or pilot execution concludes.
4. **Money and time cap** — Hard maximum direct spend (USD) and internal team hours before mandatory stop or re-approval.
5. **Measurable success criterion** — Falsifiable numerical target verified on the Outcome Review Date.
6. **Kill or pivot condition** — Pre-committed threshold that stops or alters the initiative without sunk-cost rationalizing.

Supporting metadata surrounds those six fields: status/dates, tier, separated facts vs assumptions, rejected alternatives, independent controller verdicts, human decision, delayed outcome actuals, lessons learned, and superseding links.

---

## Decision Tiers (Aggregate Commitment & Highest-Trigger Rule)

Classify every decision before review using the **highest tier triggered by any dimension across the full aggregate commitment** (for example, a 3-client pilot at `15.0h/client` commits `45.0 hours` total and is **`Critical`**, never `Material`; thresholds align exactly with [../finance/README.md](../finance/README.md)):

| Tier | Gap-Free Aggregate Classification Rules | Required Independent Review | Approval & Review Schedule |
|---|---|---|---|
| **Routine** | **All four hold**: Direct cash `<= $500.00` **AND** aggregate all-role hours `<= 8.0 hours` **AND** no external offer/price pilot, SLA, or contract change **AND** keeps cash reserve `>= $165,000` *(a healthy reserve `>= $165,000` never raises tier)* | None required (0 controller sessions) | Role owner executes; logged in role `STATE.md` |
| **Material** | **Any trigger (with zero `Critical` triggers hit)**: Direct cash `> $500.00` and `<= $3,000.00`, **OR** aggregate hours `> 8.0h` and `<= 25.0h`, **OR** a time-boxed price/offer pilot (`<= $3,000.00` cash & `<= 25.0h` aggregate) that leaves permanent public pricing, permanent/penalty SLAs, and standard contracts unchanged | **`Finance Auditor` mandatory** on any revenue, pricing, cost, or capacity bet; **`Devil's Advocate`** on external positioning or operational risk (separate fresh sessions if both run) | Explicit **Human Owner** sign-off on Decision Card + scheduled Outcome Review Date |
| **Critical** | **Any single trigger**: Direct cash `> $3,000.00`, recurring `> $500.00/mo`, **aggregate hours `> 25.0h`**, permanent public price change, permanent or penalty-backed SLA/contract change, hiring, or projected cash reserve `< $165,000` | **Both Independent Controllers** (`Finance Auditor` **AND** `Devil's Advocate`) in **two separate fresh sessions** against the same committed draft SHA | Explicit **Human Owner** sign-off with **written risk acceptance** + **30-day and 90-day** outcome review dates |

---

## Independent Review Verdicts, Precedence, and One-Round Cap

Each controller runs in a **separate fresh session** on the **exact same committed draft SHA** (without seeing the Driver's chat history or the other controller's verdict) and issues one of three verdicts:

| Verdict | Meaning | Next Step |
|---|---|---|
| **`PASS`** | Calculations check out against `finance/README.md`, aggregate caps fit `SNAPSHOT.md`, and assumptions are falsifiable. Non-blocking watchpoints may be noted. | Advances to the **Human Owner** (provided no other controller issued `CHALLENGE` or `VETO`). |
| **`CHALLENGE`** | Material defect found (missing handover reserve, sub-`60%` standalone margin, double-booked hours, or weak kill trigger) that can be fixed by revising scope or caps. | Driver gets **at most one consolidated revision** addressing all `CHALLENGE` items before **Human Owner** decision. |
| **`VETO`** | Violates a hard guardrail (`< 45.0%` direct margin on a new offer, `$153,000` cash reserve floor, Q4 non-goal, or forbidden claim in `comms/README.md`). | **Halts progression immediately and escalates to the Human Owner.** |

**Strict verdict precedence (`VETO > CHALLENGE > PASS`)**: A `PASS` from one controller **never** cancels or dilutes a `VETO` (or `CHALLENGE`) from another controller. Only the Human Owner may override a `VETO`, and doing so requires recording explicit written risk acceptance in `## Human Decision`.

### Why Debate Is Capped at One Round

Allowing Driver and Controller agents to argue back and forth across three or four turns wastes tokens and rewards whichever prompt sounds more stubborn. One proposal, one independent challenge, at most one structured revision — then the accountable human decides.

---

## How Decisions Evolve Over Time

Business assumptions regularly turn out partly wrong. Never rewrite old Decision Cards to make past reasoning look smarter than it was:

1. **Preserve original reasoning**: Once a Decision Card reaches `Accepted` or `Rejected`, its proposal, assumptions, and review sections become historical record.
2. **Record actuals on the same card**: On the **Outcome Review Date**, fill in `Actual Result`, `Variance vs Assumptions`, and `Lessons Learned` at the bottom of the original card.
3. **Supersede explicitly when policy changes**: When new evidence leads to a revised price, offer, or rule:
   - Create a new Decision Card (`DEC-2026-003`) referencing `Supersedes: DEC-2026-002`.
   - Update the old card's status header to `Superseded by DEC-2026-003 (YYYY-MM-DD)` with a concise two-sentence summary of *why* it was replaced.
   - Update current truth in `company/SNAPSHOT.md` or `finance/README.md` in the same commit so future sessions load the new baseline immediately.

### Useful Git Commands for Decision Auditing

```bash
# List all commits that approved, reviewed, or superseded decisions
git log --oneline -- business/decisions/

# Inspect exact diff when a decision transitioned from Accepted to Outcome Reviewed
git log -p -- business/decisions/EXAMPLE-pricing-pilot.md

# Search past Decision Cards by topic or constraint before re-proposing a rejected idea
git grep -n -i -C 2 "multi-tenant" -- business/decisions/
```
