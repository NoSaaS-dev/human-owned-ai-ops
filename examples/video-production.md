# Example 4 — Producing an Educational Video

> **[SYNTHETIC EXAMPLE — Northstar Relay Ltd. — Approved `2026-10-06` (In Flight on `2026-10-14` Baseline) + Simulated 45-Day Check (`2026-12-08`)]**
> Shows how the architecture coordinates a cross-functional technical media asset (`DEC-2026-007`: engineering demo + developer education) without creating multi-agent meetings, missing hidden engineering costs, or publishing unreproducible benchmarks.

---

## 1. Initial Request (`2026-10-05`)

To hit Q4 `OBJECTIVES.md` `KR3.2` (*"Ship 2 reproducible technical walkthrough videos demonstrating real TCO savings"*), Hannah Brooks proposes producing a 14-minute technical screencast:

> **"Deploying RelayForm on a Single $12/mo VPS: 300 Webhooks/Sec with PostgreSQL, TLS, and Zero SaaS Dependencies"** — complete with a companion GitHub repository containing the Docker Compose file, Caddy TLS config, `k6` load-test script, and honest failure-mode boundaries.

Because the project requires both content production (`9.5h` Hannah + `$180` disposable benchmark VMs/captioning tools) and senior systems engineering time from Marcus (`4.5h` to validate the `k6` benchmark and systemd backup timer), total aggregate effort (`14.0h > 8.0h` `Routine` cap) places it in the **`Material` decision tier**.

---

## 2. Selected Role or Station

1. **Co-Proposing Drivers (Sequential Fresh Sessions)**:
   - **Session 1 — [Relations Director](../business/roles/relations-director/CHARTER.md)**: Audience angle, script structure, proof requirements, CTA, and initial Decision Card draft (`DEC-2026-007`).
   - **Session 2 — [Production Director](../business/roles/production-director/CHARTER.md)**: Technical feasibility check on the `$12` VPS benchmark (`2 vCPU / 4 GB RAM`) and weekly capacity booking (`4.5h` Marcus scheduled in the week of `2026-10-12`, fitting inside the `20.0h/wk` combined non-core cap).
2. **Independent Controllers (Sessions 3 & 4 — separate fresh sessions on committed draft SHA)**:
   - **Session 3 — [Finance Auditor](../business/roles/finance-auditor/CHARTER.md)**
   - **Session 4 — [Devil's Advocate](../business/roles/devils-advocate/CHARTER.md)**

---

## 3. Files Loaded

- **Session 1 (Relations Director)**: `AGENTS.md`, `INDEX.md`, `SNAPSHOT.md`, `OBJECTIVES.md`, `comms/README.md`, `finance/README.md`, `decisions/README.md`, `decisions/TEMPLATE.md`, `relations-director/CHARTER.md`, `relations-director/STATE.md`.
- **Session 2 (Production Director)**: `AGENTS.md`, `INDEX.md`, `SNAPSHOT.md`, `OBJECTIVES.md`, `finance/README.md`, `production-director/CHARTER.md`, `production-director/STATE.md`, and draft `DEC-2026-007`.
- **Session 3 (Finance Auditor)**: `AGENTS.md`, `INDEX.md`, `SNAPSHOT.md`, `OBJECTIVES.md`, `finance/README.md`, `decisions/README.md`, `finance-auditor/CHARTER.md`, `finance-auditor/STATE.md`, and committed `DEC-2026-007`.
- **Session 4 (Devil's Advocate)**: `AGENTS.md`, `INDEX.md`, `SNAPSHOT.md`, `OBJECTIVES.md`, `decisions/README.md`, `comms/README.md`, `devils-advocate/CHARTER.md`, `devils-advocate/STATE.md`, and committed `DEC-2026-007`.

---

## 4. Information Intentionally Excluded

- **`development/CONTRACT.md` and `development/stations/*`**: Companion demo scripts live in a standalone public example repo, not the core `relayform` production factory pipeline.
- **Client delivery runbooks and `EXAMPLE-pricing-pilot.md`**: Excluded per Level 1 stopping rules.
- **Prior session chat transcripts**: Each session communicated exclusively through the committed `DEC-2026-007` Markdown draft on branch `proposal/video-1-single-vps`.

---

## 5. Proposed Output (`DEC-2026-007` & Video Production Plan)

### Six-Field Decision Card Summary
1. **Expected business result**: Establish credible organic search/developer proof for self-hosted webhook TCO, generating `>= 250` companion repo clones and `>= 3` qualified ICP discovery calls (from teams realizing they want our fixed-scope HA Terraform Production Setup — currently `$3,500` under active pilot `DEC-2026-002` and assumed to reset to `$4,500` `[A-Price]` at the `2026-10-14` pilot review before the `2026-10-24` video publish date) within 45 days.
2. **Owner and dependencies**: Hannah Brooks owns script, voiceover, editing, and publishing (`9.5h`); Marcus Chen builds and verifies the reproducible Ubuntu 24.04 + `k6` benchmark repo (`4.5h` booked in the week of `2026-10-12`, bringing Marcus + Priya's weekly non-core allocation to `14.5h / 20.0h` in `production-director/STATE.md`).
3. **Deadline**: Companion repo frozen `2026-10-16`; final video published `2026-10-24`.
4. **Money and time cap**: `$180` cash (`$30` disposable benchmark VPS instances + `$150` audio cleanup/captioning); `14.0 hours` total team cap (`9.5h * $75 + 4.5h * $100 = $1,162.50` labor + `$180` cash = **`$1,342.50` full economic cost**).
5. **Measurable success criterion**: By `2026-12-08` (45 days): `>= 250` clones/stars on companion repo, `>= 40%` average retention through minute 10 (the `k6` load test + honest limits section), and `>= 3` discovery calls citing the video.
6. **Kill or pivot condition**: If Video #1 + Video #2 combined generate `< 3` qualified discovery calls after 45 days, pause video production in Q1 and reallocate Hannah's hours to written migration guides (which already proved `4` calls/guide).

### Video Chapter Outline (13m 45s — Zero Fluff)
- `00:00–01:15` — The math: `$2,400/mo` SaaS webhook bill vs `$12/mo` 2-vCPU VPS (`25M` events/mo workload stated upfront).
- `01:15–05:30` — Clean Ubuntu 24.04 deploy: Docker Compose, PostgreSQL WAL tuning, automatic TLS via Caddy, outbound worker pool.
- `05:30–09:15` — Live `k6` load test from a separate region VM: `320 req/s` sustained (`p99 < 38ms`), killing downstream target to demonstrate DLQ capture and `v1.8` batch replay.
- `09:15–12:30` — **When NOT to run a single $12 VPS**: Honest breakdown of single-disk/single-AZ failure modes, kernel reboot windows, and when you actually need multi-AZ RDS + Terraform HA.
- `12:30–13:45` — Clone the exact benchmark repo (MIT) or book a fixed-scope HA Production Setup (outro voiceover recorded after `2026-10-14` pricing confirmation) if your team wants multi-AZ infrastructure handed over in two weeks.

---

## 6. Review and Approval (`2026-10-05..2026-10-06`)

1. **Session 2 — Production Director Check (`2026-10-05`)**:
   - Confirmed Marcus + Priya retain `5.5h` buffer after booking `4.5h` in the week of `2026-10-12` (`14.5h / 20.0h` non-core cap in `production-director/STATE.md`), provided `k6` runs from a **separate** generator VM so load generation does not steal CPU from the `$12` target VPS.

2. **Session 3 — Finance Auditor Verdict (`2026-10-06`): `PASS`**:
   - Verified `Material` tier (`$180.00 <= $3,000` cash; `14.0h <= 25.0h` aggregate hours) and full economic cost (`9.5h * $75 + 4.5h * $100 + $180 = $1,342.50`).
   - Verified payback under **both** active `2026-10-06` pricing and assumed post-pilot pricing (`[A-Price]`): even at the active `$3,500` pilot (`$2,047.50` planned contribution at `14.0h`), **1 closed setup exceeds full production cost (`+$705.00`)**; under assumed `$4,500` post-pilot pricing (`$2,832.50` contribution at `16.0h` target), `< 0.5` closed setups breaks even. On `2026-10-06`, `$180.00` is the **sole approved Q4 discretionary cash commitment** against the `$41,000` reserve buffer above the `$153,000` cash floor (`DEC-2026-006` had not yet been proposed).

3. **Session 4 — Devil's Advocate Verdict (`2026-10-06`): `PASS` with 2 Non-Blocking Guardrails**:
   - Confirmed the `09:15–12:30` *"When NOT to run a single $12 VPS"* chapter satisfies `comms/README.md` Section 2 (*"State failure modes upfront"*) and naturally points regulated Series A–C buyers toward the multi-AZ HA setup.
   - **Guardrails**: (a) Pin exact Docker image digest and Ubuntu/PostgreSQL versions in the companion repo `README.md` with benchmark date `2026-10`; (b) Do not hardcode an unapproved `$4,500` price into the final outro voiceover until the `2026-10-14` pricing review concludes.

4. **Human Decision (Elena Vance — `2026-10-06`)**:
   - `Approved` with `Outcome Review Date: 2026-12-08`.

---

## 7. Changes to Persistent Knowledge & `2026-10-14` Baseline Re-Evaluation

- Recorded `DEC-2026-007` (`Accepted`) in `business/decisions/README.md` (`$180` cash cap / `14.0h` cap).
- Updated `business/roles/production-director/STATE.md` (`3 lines` — `4.5h / 4.5h` Marcus tech work completed by `2026-10-14`).
- Updated `business/roles/relations-director/STATE.md` (`3 lines` — `12.0h / 14.0h` total hours and **`$180.00 / $180.00` cash spent** as of `2026-10-14`; editing captions for `2026-10-24` publish).
- **`2026-10-14` Pricing Re-Evaluation**: Following `2026-10-14` approval of `DEC-2026-003` (`$4,500` permanent Setup price; `$2,832.50` target contribution at `16.0h`), assumption `[A-Price]` was confirmed as active policy, clearing Hannah to record the `$4,500` CTA in the `12:30–13:45` outro before the `2026-10-24` release. *(Cumulative Q4 approved discretionary cash on `2026-10-14` stands at `$1,380.00` after `DEC-2026-006` added `$1,200.00` on `2026-10-08`.)*

---

## 8. Simulated 45-Day Outcome Evaluation (`2026-12-08` Post-Baseline Projection)

- **Simulated actuals**: Delivered in `13.5 hours` (`4.5h * $100 = $450.00` Marcus + `9.0h * $75 = $675.00` Hannah = `$1,125.00` labor) plus **`$180.00` cash** (matching the `$180.00` spent by `2026-10-14`, zero additional cash outlay) = **`$1,305.00` total economic cost**. Reached `6,800` views, `48%` retention at minute 11, **`410` companion repo clones**, and **`4` qualified discovery calls** — closing **2 `$4,500` Setups** (`2 * $2,832.50 = $5,665.00` direct gross profit contribution vs `$1,305.00` full cost = **`4.34x` payback**).
- **Simulated persistent update**: Logs `13.5h` empirical baseline for technical benchmark videos in `business/finance/README.md` and unblocks Video #2 for December (`KR3.2`).

---

## Cross-Example Synthesis: One Architecture, Four Workflows

| Workflow | Entry Artifact | Active Workers | Independent Verification | Human Gate | Persistent Memory Update |
|---|---|---|---|---|---|
| **1. Consulting Service** (`DEC-2026-005`) | Founder commercial question | Strategist | Fresh Finance Auditor + fresh Devil's Advocate (`Critical` tier) | Founder adjudicates 3-client pilot | Decision Card + `decisions/README.md` + `STATE.md` |
| **2. Marketing Campaign** (`DEC-2026-006`) | Q4 inbound pipeline gap (`O3`) | Relations Director | Fresh Finance Auditor + fresh Devil's Advocate (`Material` tier) | Founder approves `$1,200` / `20.0h` cap | Decision Card + `comms/README.md` attribution baseline |
| **3. Software Feature** (`Issue #183` -> `PR #184`) | GitHub `Issue #183` | `01-triage` -> Maintainer Gate -> `02-developer` | `03-reviewer` (distinct GitHub account) + CI + deterministic `04-watchdog` | Engineer accepts Preview & tags `v1.8.0` | Merged `PR #184`, AC tests, non-tx `CONCURRENTLY` migration, docs |
| **4. Educational Video** (`DEC-2026-007`) | `KR3.2` technical proof brief | Relations + Production Directors | Fresh Finance Auditor + fresh Devil's Advocate (`Material` tier) | Founder approves `$180` / `14.0h` cap | Decision Card + reproducible benchmark repo + `STATE.md` |
