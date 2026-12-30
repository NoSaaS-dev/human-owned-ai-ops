# Synthetic Cockpit Dashboard Example

> **[SYNTHETIC EXAMPLE — Northstar Relay Ltd. — Canonical Baseline `2026-10-14 18:00 UTC`]**
> This document illustrates how a Cockpit interface renders the **TODAY** and **ENGINEERING** views for our fictional six-person company (*Northstar Relay Ltd.*) at the close of **Wednesday, 2026-10-14 (`18:00 UTC`)** — matching `business/company/SNAPSHOT.md`, `business/decisions/README.md`, and all five role `STATE.md` files. All metrics, links, commits, dollar figures, and meetings below are synthetic. No live dashboard code is bundled in this starter.

---

## Attention Routing Summary

Cockpit filters background activity so the founder only acts on human gates and exceptions:

```mermaid
flowchart TD
    Signals[27 Active Signals Across<br/>Git + GitHub + OpenHands + Calendar] --> Filter{Cockpit Exception<br/>& Gate Filter}
    Filter -->|22 healthy routine items| Quiet[Collapsed Telemetry<br/>Green Stations & On-Track Tasks]
    Filter -->|2 human gates| Gates[Action Required Now<br/>1 Challenged Critical Decision DEC-2026-005<br/>1 Preview Ready for Release PR #184]
    Filter -->|3 operational alerts| Alerts[Exceptions & Watchlist<br/>1 Retry-Capped PR #187<br/>1 Client DNS Stall Kestrel Health<br/>1 DEC-2026-003 Handover Cap Watch]
```

---

## View 1: TODAY

**Snapshot timestamp**: `2026-10-14 18:00 UTC` · **Mode**: `Read-Only Aggregation` · **Owner**: Elena Vance (Founder)

### Current Priorities (Source: `business/company/OBJECTIVES.md`)

| Objective | Q4 Target | Current Reading (`2026-10-14`) | Status | Source Record |
|---|---|---|---|---|
| **O1 — Standardized Setup Revenue** | Close 6 Q4 fixed-scope Production Setups at `>= 60.0%` standalone direct margin | `0 / 6` closed in Q4 yet; Q3 `$3,500` pilot halted at `44.89%` (`n = 3`); `$4,500` `DEC-2026-003` (`63.90%` modeled) approved today | Reset to `$4,500` | [OBJECTIVES.md](../business/company/OBJECTIVES.md) |
| **O2 — Core Engine Reliability** | Ship RelayForm `v1.8.0` DLQ replay + `<= 15m` Ubuntu installer + `0` P1 bugs | DLQ replay in preview (`Issue #183` / `PR #184`); installer at `19m`; `0` P1 bugs | Preview ready | [OBJECTIVES.md](../business/company/OBJECTIVES.md) |
| **O3 — Organic Technical Pipeline** | Publish 4 migration guides + 2 video walkthroughs -> `12` ICP calls/mo | `2` guides live (`5` ICP calls Oct 1–14); `DEC-2026-006` & `DEC-2026-007` in flight | In progress | [OBJECTIVES.md](../business/company/OBJECTIVES.md) |

### Pending Decisions & Today's Decision Transitions (Source: `business/decisions/README.md`)

| ID | Tier | Proposal / Review Item | Controller Verdicts | Status / Required Human Action | Source Link |
|---|---|---|---|---|---|
| `DEC-2026-005` | **Critical** (`45.0h` agg) | Technical Webhook Evidence Readiness Assessment (`$4,000`, 3-client pilot) | Finance Auditor: `CHALLENGE` (`15.0h` + `$50` cap = `$1,550` -> `60.66%`; `$0` Setup discount)<br/>Devil's Advocate: `CHALLENGE` (renamed + non-CPA SOW clause + 1/wk cap) | **`Challenged`** — Revised Draft v2 ready; Elena to approve or reject | [examples/business-decision.md](../examples/business-decision.md) |
| `DEC-2026-003` *(supersedes `002`)* | **Critical** (permanent price/SLA) | Permanent `$4,500` Setup Price + 14-Day / `6.0h` Handover Cap | `DEC-2026-002` 45d review logged (`44.89%` direct margin, `< 45%` escalation); `DEC-2026-003` received `PASS` + `PASS` | **`Accepted` today (`2026-10-14`)** — Next 30d review `2026-11-13` | [EXAMPLE-pricing-pilot.md](../business/decisions/EXAMPLE-pricing-pilot.md) |

### Today's Meetings (Source: Read-Only Calendar Feed)

| Time (UTC) | Meeting | Participants | Linked Operational Context |
|---|---|---|---|
| `13:00–13:30` | Weekly Delivery & Capacity Sync *(completed)* | Elena, Marcus, Tomas | [production-director/STATE.md](../business/roles/production-director/STATE.md) · Client #4 DNS pause confirmed |
| `15:00–15:45` | Discovery Call — FinLedger Ops Team *(completed)* | Elena, Tomas | [SNAPSHOT.md](../business/company/SNAPSHOT.md) · First prospect pitched at `$4,500` `DEC-2026-003` tier |
| `17:00–17:30` | Monthly Bookkeeping & Margin Check *(completed)* | Elena, External Bookkeeper | [finance/README.md](../business/finance/README.md) · Verified `DEC-2026-002` `44.89%` direct margin & Oct MTD AI spend |

### Active Business Initiatives (Source: `business/roles/*/STATE.md`)

| Initiative | Driver Role | Owner | Deadline | Progress vs Cap | Health |
|---|---|---|---|---|---|
| *"Own Your Webhook Queue"* (`DEC-2026-006`) | Relations Director | Hannah Brooks | `2026-10-28` | `11.0h / 20.0h` · `$420 / $1,200` | On track ([walkthrough](../examples/marketing-campaign.md)) |
| Single-VPS `$12/mo` Video #1 (`DEC-2026-007`) | Production + Relations | Marcus & Hannah | `2026-10-24` | `12.0h / 14.0h` · `$180 / $180` | Editing captions ([walkthrough](../examples/video-production.md)) |
| Client #4 (*Kestrel Health*) setup (`DEC-2026-002`) | Production Director | Tomas Lindqvist | `2026-10-17` (paused) | `9.5h / 14.0h` | Paused 48h on client DNS |

### Blockers & Exceptions

| Severity | Domain | Blocker Summary | Recommended Human Action |
|---|---|---|---|
| **High** | Engineering | `PR #187` (`Issue #186`: *Zero-downtime signing secret rotation with dual-key window*) hit bounded retry cap (`2/2` failed CI attempts on `test_dual_key_rollback`) | Marcus reserved `2.0h` Thursday morning for manual migration rollback fix; automation paused (`needs-human`) |
| **Medium** | Delivery | Client #4 (*Kestrel Health*) has not delegated `webhooks.kestrel.example` TLS DNS record (48h overdue) | SLA clock paused under prerequisite rule; 10-day auto-reschedule clause active |
| **Watch** | Finance | Completed `$3,500` pilot cohort (`n = 3`) averaged `19.0h` all-role delivery (`10.5h` build/close + `8.5h` post-cutover Q&A) = `44.89%` direct margin (`< 45%` floor); program total at `74.5h` vs `64.0h` cap | `$3,500` price retired today; Client #4 paused at `9.5h` (`+4.5h` completion allowance authorized once DNS unblocks); `17.5h` cap active on `$4,500` `DEC-2026-003` |

### Financial Indicators (Source: `SNAPSHOT.md` + `finance-auditor/STATE.md`)

| Metric | Current Value (`2026-10-14`) | Policy Threshold / Cap | Status |
|---|---|---|---|
| **Operating cash reserve** | `$194,000` (`11.41 mo` at `$17k/mo` stress burn; `5.08 mo` zero-rev) | Hard floor: `>= $153,000` (`9.00 mo` stress burn) | Healthy (`+$41,000` buffer) |
| **Monthly net revenue (30d trailing)** | `$40,800` net (`$27,100` retainers + `$13,700` setup milestones) | Monthly baseline gross burn: `$38,200` | Net positive (`+$2,600/mo`) |
| **Standalone direct gross margin** | `44.89%` on closed `$3,500` pilot (`n = 3`); `73.6%` on retainers | Floor: `>= 60.0%` standalone per offer (`< 45%` stop) | Pilot halted -> `$4,500` `DEC-2026-003` (`63.90%` modeled) |
| **Approved Q4 discretionary cash** | `$600` spent / `$1,380` approved (`+$150` pending in `005`) | Per-card `Material`/`Critical` caps | Within approved caps |
| **MTD Infrastructure + AI spend** | `$318.00` (`$190.00` infra + **`$128.00` AI**) | `$750.00/mo` total (`$200` infra + **`$550` AI**) | Healthy (**`23.3%` of `$550` AI cap**; `42.4%` combined) |

---

## View 2: ENGINEERING

**Tracked Repositories**: `northstar-relay/relayform` (core OSS), `northstar-relay/client-installers` (private) · **Runtime**: Self-Hosted OpenHands (Docker sandboxed)

### Pipeline Flow Snapshot

```mermaid
flowchart TD
    T["01 Triage (factory-triage)<br/>1 issue in triage (#191)"] --> D["02 Developer (factory-developer)<br/>1 active draft PR (#189 for #188)"]
    D --> R["03 Reviewer (factory-reviewer)<br/>2 non-draft PRs evaluated"]
    D --> CI["CI Suite<br/>lint + unit + integration + migration"]
    R --> W["04 Watchdog (No-LLM Python)<br/>1 preview-ready (#184) / 1 needs-human (#187)"]
    CI --> W
    W --> P["Staging Preview<br/>PR #184 verified at a94f21c"]
    P --> Rel(["Human Release Gate<br/>v1.8.0 awaiting tag on 2026-10-16"])
```

### Active Development Tasks

| Issue | Linked PR | Repo | Title | Pipeline Stage | Assigned Identity | Elapsed |
|---|---|---|---|---|---|---|
| `Issue #191` | — | `relayform` | Add `--dry-run` flag to CLI archive prune command | `01-triage` (verifying AC) | `ns-triage-bot` | `6m` |
| `Issue #188` | `PR #189` | `relayform` | Document PostgreSQL 17 upgrade path in operator guide | `02-developer` (draft branch pushed) | `ns-dev-bot` | `18m` |
| `Issue #186` | `PR #187` | `relayform` | Zero-downtime signing secret rotation with dual-key window | **Escalated — Retry Cap (`2/2`)** | `needs-human` (`mchen`) | `3h 12m` |
| `Issue #183` | `PR #184` | `relayform` | Dead-letter queue batch replay preserving original HMAC headers | `preview-ready` | Awaiting `mchen`/`evance` tag | `1d 4h` |

### Automation Station Status

| Station | Runner & Profile | Trigger | Last Run (UTC) | 7-Day Runs | Failures | Status |
|---|---|---|---|---|---|---|
| `01-triage` | OpenHands Conversation (`factory-triage`) | Poll `*/15 * * * *` | `17:45` (`COMPLETED`) | `46` | `0` | Healthy |
| `02-developer` | OpenHands Conversation (`factory-developer`) | Maintainer `ready-for-dev` | `17:42` (`RUNNING` `PR #189`) | `14` | `1` (timeout) | Healthy |
| `03-reviewer` | OpenHands Conversation (`factory-reviewer`) | Same-repo non-draft PR sync | `16:50` (`COMPLETED` `PR #187`) | `19` | `0` | Healthy |
| `04-watchdog` | **Deterministic Python Script (No LLM)** | Poll `*/5 * * * *` | `17:55` (`COMPLETED`) | `2,016` | `0` | Healthy |

### Open Pull Requests — 40-Char SHA & CI Manifest Freshness

| PR (`Issue`) | Head SHA (7-char display / 40-char verified) | Author | Independent Review (40-Char SHA Match) | CI Checks (Per-Suite Non-Zero Count) | Retries | Watchdog Transition |
|---|---|---|---|---|---|---|
| `PR #184` (`#183`) | `a94f21c` (`a94f21c8e3d04b72f5196c38a104e7d29b53c610`) | `ns-dev-bot` | `APPROVED` by `ns-review-bot` on `a94f21c...c610` | `PASS` — 312 unit, 48 integration, non-tx migration `018` up/down | `1 / 2` | **`PROMOTE_TO_PREVIEW`** |
| `PR #187` (`#186`) | `7c03e8b` (`7c03e8b4d12a9f65c0831e47b296d5a8f1402c93`) | `ns-dev-bot` | `REQUEST_CHANGES` by `ns-review-bot` on `7c03e8b...2c93` | `FAIL` — `test_dual_key_rollback` exit 1 | `2 / 2` | **`ESCALATE_RETRY_CAP` (`needs-human`)** |
| `PR #189` (`#188`) | `3d81b04` (`3d81b04a7e5c29d18460f3b2c917e5a4d082f165`) | `ns-dev-bot` | Pending (`draft` PR) | `RUNNING` | `0 / 2` | **`NOOP_INACTIVE` (Draft)** |

### Delivery Readiness & Human Release Queue

| Release Candidate | Preview Environment (`preview_sha`) | Smoke & Contract Evidence | Rollback Plan | Human Action Required |
|---|---|---|---|---|
| **RelayForm `v1.8.0-rc1`** (`PR #184` / `Issue #183`) | `https://preview-pr-184.internal.example` (`a94f21c...c610`) | Replay verified on 1,000 synthetic DLQ events; multi-value HMAC header parity `100%`; non-transactional `CONCURRENTLY` index migration reversible via `down_018.sql` | `git revert a94f21c8e3d04b72f5196c38a104e7d29b53c610` + run non-tx `down_018.sql` (`DROP INDEX CONCURRENTLY`, `< 2 min`, zero table lock) | Marcus or Elena to complete product acceptance and tag `v1.8.0` on `2026-10-16` |

### AI Execution Costs (Month-to-Date: Oct 1–14, 2026)

| Workload / Station | Agent Profile | Invocations | Input / Output Tokens | MTD Cost (USD) | Cost Efficiency Note |
|---|---|---|---|---|---|
| `01-triage` | `factory-triage` | `38` issues | `1.9M / 0.2M` | `$5.80` | Scoped to issue + `CONTRACT.md` + local `README.md` |
| `02-developer` | `factory-developer` | `19` runs | `18.4M / 1.6M` | `$76.40` | `$6.95` avg per merged PR (`11` merged MTD) |
| `03-reviewer` | `factory-reviewer` | `24` reviews | `7.2M / 0.5M` | `$29.10` | Fresh diff + CI artifact check; zero developer chat history |
| `04-watchdog` | **None (`script` runner)** | `3,960` polls | `0 / 0` | **`$0.00`** | Scheduled 5-min polls (`Oct 01 00:00` – `Oct 14 17:55 UTC` inclusive) run at `$0` LLM cost |
| Business Role Sessions (`business/`) | `ops-management` | `14` sessions | `2.1M / 0.3M` | `$16.70` | Progressive Level 0–2 loading keeps sessions small |
| **Total MTD AI Spend** | — | — | **`29.6M / 2.6M`** | **`$128.00`** | **`23.3%` of `$550.00` monthly AI sub-budget** (`$750.00` combined infra+AI cap) |
