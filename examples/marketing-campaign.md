# Example 2 — Planning and Reviewing a Marketing Campaign

> **[SYNTHETIC EXAMPLE — Northstar Relay Ltd. — Approved `2026-10-08` (In Flight on `2026-10-14` Baseline) + Simulated 45-Day Check (`2026-12-10`)]**
> Shows how the same progressive context and Driver/Controller structure governs a technical marketing campaign (`DEC-2026-006`) — preventing vanity metrics, uncosted engineering interruptions, and unverified competitor claims.

---

## 1. Initial Request (`2026-10-07`)

Northstar Relay needs to grow qualified ICP discovery calls from `7/month` to `12/month` (`OBJECTIVES.md` `O3` / `KR3.3`) without violating its PPC paid-ad ban (`Non-Goal #3`).

Hannah Brooks (Developer Content & Partnerships) proposes running a focused three-week technical campaign — **"Own Your Webhook Queue"** — featuring two runnable dual-write migration guides (Guides #3 and #4, reusing the Docker dual-write test harness already built for Guide #1), an open-source Python TCO calculator comparing per-event SaaS billing against self-hosted VPS/cloud infrastructure, and one editorial sponsor slot in a systems-engineering newsletter (`$1,100`).

---

## 2. Selected Role or Station

- **Proposing Driver (Session 1)**: [Relations Director](../business/roles/relations-director/CHARTER.md) — campaign brief, channel plan, proof artifacts, and `Material`-tier Decision Card (`DEC-2026-006`: `$1,200` aggregate cash spend `<= $3,000` and `20.0h` aggregate effort `<= 25.0h`).
- **Independent Controllers (Sessions 2 & 3 — separate fresh sessions on committed Draft v1 SHA)**:
  - **Session 2 — [Finance Auditor](../business/roles/finance-auditor/CHARTER.md)**: full TCO calculation (cash + Hannah's `$75/hr` labor + Marcus's `$100/hr` review labor), Guide #1 harness-reuse check against the `14.0h` standalone median, and breakeven math.
  - **Session 3 — [Devil's Advocate](../business/roles/devils-advocate/CHARTER.md)**: verification of competitor pricing citations and check against [../business/comms/README.md](../business/comms/README.md) forbidden claims.

---

## 3. Files Loaded

### Session 1 (Relations Director)
- **Level 0**: `AGENTS.md`, `INDEX.md`, `business/company/SNAPSHOT.md`, `business/company/OBJECTIVES.md`, `business/roles/relations-director/CHARTER.md`, `business/roles/relations-director/STATE.md`
- **Level 1**: `business/comms/README.md`, `business/finance/README.md`, `business/decisions/README.md`, `business/decisions/TEMPLATE.md`
- **Level 2**: None needed (Guide #1 baseline metrics were already summarized in `relations-director/STATE.md`).

### Session 2 (Finance Auditor) & Session 3 (Devil's Advocate)
- **Session 2**: `AGENTS.md`, `INDEX.md`, `SNAPSHOT.md`, `OBJECTIVES.md`, `finance/README.md`, `decisions/README.md`, `finance-auditor/CHARTER.md`, `finance-auditor/STATE.md`, and `DEC-2026-006`.
- **Session 3**: `AGENTS.md`, `INDEX.md`, `SNAPSHOT.md`, `OBJECTIVES.md`, `decisions/README.md`, `comms/README.md`, `production-director/STATE.md`, `devils-advocate/CHARTER.md`, `devils-advocate/STATE.md`, and `DEC-2026-006`.

---

## 4. Information Intentionally Excluded

- **`development/stations/*` and `integrations/openhands/*`**: Campaign planning does not touch software delivery pipeline configs.
- **Historical Q1/Q2 closed decisions**: Stopped at Level 1 because `finance/README.md` (`14.0h` median per migration guide) and `relations-director/STATE.md` (`4` qualified calls from Guide #1) already held the required empirical baselines.
- **Proposing session transcript**: Excluded from Controller session.

---

## 5. Proposed Output (`DEC-2026-006` + Campaign Plan)

- **1. Expected business result**: Generate **`>= 8` qualified ICP discovery calls** and **`>= 2` closed Production Setups** within 45 days of campaign launch (`O3` `KR3.1` & `KR3.3`; modeled against both active `$3,500` `DEC-2026-002` pilot pricing and assumed post-pilot `$4,500` pricing `[A-Price]`, pending the `2026-10-14` pilot review).
- **2. Owner and dependencies**: Hannah Brooks owns writing, newsletter sponsor copy, and TCO calculator README (`18.0 hours` across 3 weeks); Marcus Chen verifies dual-write bash/Python cutover scripts (`2.0 hours` total — fits inside remaining `5.5h/wk` non-core engineering buffer).
- **3. Deadline**: All assets live and newsletter sponsorship runs by `2026-10-28`; attribution review on `2026-12-10`.
- **4. Money and time cap**:
  - Direct cash cap: **`$1,200`** (`$1,100` *Systems Weekly* newsletter sponsorship — editorial text slot, not PPC ad platform; `$100` cloud benchmark runs).
  - Labor cap: **`20.0 hours`** (`18h * $75 + 2h * $100 = $1,550` internal labor cost -> **`$2,750` total fully loaded campaign investment**).
- **5. Measurable success criterion**:
  - Primary commercial metric: `>= 6` qualified discovery calls attributing the migration guides, TCO script, or newsletter issue within 45 days, and **`>= 2` closed Production Setups** (clearing full-cost payback under both `$3,500` pilot pricing and `[A-Price]` `$4,500` pricing).
  - Technical leading indicator: `>= 400` clones/runs of the open-source TCO & dual-write migration repository.
- **6. Kill or pivot condition**: Do **not** renew or buy a second `$1,100` newsletter sponsorship slot unless the first placement drives `>= 3` qualified ICP discovery inquiries within 21 days (tracked via dedicated `/migrate` architecture checklist link, zero email-gate popups).
- **Key pricing assumption on `2026-10-07` (`[A-Price]`)**: Assumes the `2026-10-14` outcome review of `DEC-2026-002` will raise Production Setup pricing from `$3,500` to `$4,500` before campaign leads close in late October / November.

---

## 6. Review and Approval (`2026-10-07..2026-10-08`)

1. **Session 2 — Finance Auditor Verdict (`2026-10-07`): `PASS`**:
   - Verified `Material` tier (`$1,200.00 <= $3,000` cash; `20.0h <= 25.0h` aggregate hours) and verified why two incremental guides fit inside `20.0h` vs the `14.0h` standalone median (`finance/README.md`): Guides #3 and #4 reuse Guide #1's committed Docker Compose + dual-write replay harness (`7.0h` writing + `1.0h` Marcus verification each = `16.0h`, plus `4.0h` Hannah on the Python TCO script & newsletter copy = **`20.0h` hard cap**).
   - Verified full economic cost: `$1,200.00` cash + `$1,550.00` internal labor (`18.0h * $75 + 2.0h * $100`) = **`$2,750.00`**.
   - **Single-deal vs 2-deal payback sensitivity (separating active `$3,500` price from unapproved `$4,500` assumption `[A-Price]` on `2026-10-07`)**:
     - At **active `$3,500` pilot pricing & `14.0h` planned delivery** (`$3,447.50` net - `$1,400.00` cost = `$2,047.50` contribution): **1 closed deal leaves `-$702.50`** after `$2,750.00` full campaign cost (`2` deals yield `+$1,345.00`).
     - At **assumed `$4,500` pricing (`[A-Price]`) & `16.0h` target delivery** (`$4,432.50` net - `$1,600.00` cost = `$2,832.50` contribution): **1 closed deal yields `+$82.50`** net after full campaign cost.
     - At **assumed `$4,500` pricing (`[A-Price]`) & `17.5h` hard labor cap** (`$4,432.50` net - `$1,750.00` cost = `$2,682.50` contribution): **1 closed deal leaves `-$67.50`** after full campaign cost (`2` deals yield `+$2,615.00` — confirming why Field 5 requires `>= 2` closed setups for robust breakeven).
   - Flagged `$1,100` fixed editorial newsletter sponsorship for explicit founder confirmation under `OBJECTIVES.md` Non-Goal #3 (which prohibits algorithmic PPC ad bidding > `$500`, not fixed developer newsletter sponsorships).

2. **Session 3 — Devil's Advocate Verdict (`2026-10-07`): `CHALLENGE`**:
   - **Finding**: Draft TCO table compared RelayForm against *"Competitor X Enterprise Tier (~$4,800/mo for 100M events)"* based on anecdotal prospect remarks rather than a verifiable public pricing URL (`comms/README.md` Section 2).
   - **Required fix**: Restrict named comparisons strictly to publicly listed self-serve per-million-event overage tiers with an explicit `"Source: Public pricing page accessed 2026-10-07"` footnote, and let users pass their own contract rate into the CLI TCO script (`--current-monthly-bill`).

3. **Single Revision & Founder Approval (`2026-10-08`)**:
   - On `2026-10-07`, Hannah replaced the anecdotal enterprise row with dated public overage math (`2026-10-07`) plus `--current-monthly-bill`, and set the Field 5 commercial breakeven gate to `>= 2` closed Production Setups.
   - **Elena Vance (Founder)** approved `DEC-2026-006` on `2026-10-08`, confirming fixed editorial newsletter sponsorship is permitted and setting `Outcome Review Date: 2026-12-10`.

---

## 7. Changes to Persistent Knowledge & `2026-10-14` Baseline Re-Evaluation

- Recorded `DEC-2026-006` (`Accepted`) in `business/decisions/README.md` (`$1,200` cash cap / `20.0h` cap).
- Updated `business/roles/relations-director/STATE.md` (`5 lines` changed — as of `2026-10-14`, `11.0h / 20.0h` and `$420 / $1,200` spent MTD).
- Updated `business/roles/finance-auditor/STATE.md` (`3 lines` changed — logged `$1,200.00` approved Q4 discretionary cap, bringing cumulative Q4 approved discretionary cash to `$1,380.00` alongside `DEC-2026-007`; `$420.00` spent MTD).
- Updated `business/roles/production-director/STATE.md` (`2 lines` changed — reserved `0.5h` Marcus accuracy check on Guide #3 CLI flags).
- **`2026-10-14` Pricing Re-Evaluation**: Upon approval of `DEC-2026-003` (`$4,500` permanent Setup price, `16.0h` target / `17.5h` hard cap) on `2026-10-14`, assumption `[A-Price]` was ratified as active policy ahead of the `2026-10-28` campaign launch (`+$82.50` single-deal net at `16.0h` target; `-$67.50` at `17.5h` hard cap).

---

## 8. Simulated 45-Day Outcome Evaluation (`2026-12-10` Post-Baseline Projection)

- **Simulated actuals**: Spent `$1,165.00` cash and `19.5` team hours (`17.5h * $75 = $1,312.50` Hannah + `2.0h * $100 = $200.00` Marcus = `$1,512.50` labor -> **`$2,677.50` total economic cost**). Generated **`620` migration repo clones** and **`9` qualified ICP discovery calls** (`6` from organic search/GitHub referrals to the dual-write guides, `3` directly from the *Systems Weekly* newsletter issue). Closed **3 `$4,500` Production Setups** (`$13,500.00` gross bookings; `3 * $2,832.50 = $8,497.50` direct gross profit contribution -> **`3.17x` full-cost payback** in 45 days).
- **Simulated persistent update**: Logs `$1,100 / 3 = $366.67` newsletter cash cost per newsletter-attributed ICP call in `business/comms/README.md` and `business/finance/README.md` for Q1 planning.
