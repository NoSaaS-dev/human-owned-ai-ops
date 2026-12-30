# Human Control Layer — Cockpit (Reference Architecture)

> **Scope note**: This directory documents **Cockpit** as a **reference architecture** and provides a synthetic Markdown illustration in [example-dashboard.md](example-dashboard.md). This starter repository does **not** include Cockpit web application code, API servers, or data adapters. You can adopt the business and development workflows in this starter immediately using Git and Markdown alone, and introduce a Cockpit layer later when multi-project volume justifies unified aggregation.

---

## Why a Human Control Layer Exists

Once an organization runs automated software delivery pipelines alongside Git-backed business decisions across several repositories, operational truth exists in multiple authoritative systems:

- Markdown files and Decision Cards in your operational Git repository (`business/`)
- Issues, pull requests, CI runs, and release tags on your Git host (`development/`)
- Agent conversations, automation runs, and token spend in your agent runtime (`integrations/openhands/`)
- Daily commitments in your calendar and cash indicators in your accounting export

Checking five browser tabs every morning wastes founder attention; letting AI agents act autonomously without visibility surrenders control. **Cockpit** solves the attention problem: it is a **lightweight, read-only-by-default aggregation and decision-support interface** that surfaces exceptions, pending human approvals, and delivery readiness in one place while keeping every underlying record in its authoritative home.

---

## System Relationships

```mermaid
flowchart TB
    Human([Human Owner])

    subgraph Cockpit["Cockpit — Lightweight Aggregation & Control Layer"]
        Today[TODAY View<br/>Executive & Operational Triage]
        Eng[ENGINEERING View<br/>Pipeline Readiness & AI Spend]
        Gate{Explicit Human<br/>Authorization Gate}
    end

    subgraph Knowledge["Shared Operational Knowledge (Git + Markdown)"]
        Snap[company/SNAPSHOT.md & OBJECTIVES.md]
        Dec[decisions/*.md & Outcome Dates]
        Roles[roles/*/STATE.md]
        Fin[finance/README.md Baselines]
    end

    subgraph Factory["Software Factory (development/)"]
        GH[GitHub Issues, PRs, CI & Previews]
        OH[OpenHands Stations, Runs & Cost Telemetry]
    end

    subgraph External["External Operational Signals"]
        Cal[Calendar Events<br/>iCal / CalDAV / API]
        Acct[Accounting / Cash Summary<br/>Read-Only Export]
    end

    Knowledge -->|Read-only parse & deep links| Today
    External -->|Read-only adapters| Today
    Factory -->|Read-only status & cost metrics| Eng
    Factory -->|Blocked items & release gates| Today

    Human -->|Inspects exceptions| Today
    Human -->|Inspects pipeline| Eng
    Human -->|Approves decision or release| Gate
    Gate -->|Writes signed commit / tag / merge<br/>to authoritative source| Knowledge
    Gate -->|Triggers authorized release| GH
```

| Layer | Role in the Architecture | What Happens If Cockpit Is Offline |
|---|---|---|
| **Human Owner** | Holds non-delegable accountability for strategy, budget, veto overrides, and production releases | Inspects Git, GitHub, and runtime UIs directly |
| **Cockpit** | Aggregates cross-system state, highlights exceptions, and links directly to source artifacts | **Zero data loss** — Cockpit stores no primary operational memory |
| **Software Factory** (`development/`) | Executes automated Triage, Developer, Reviewer, CI, and deterministic Watchdog steps | Continues running within bounded station contracts; pauses at human release gates |
| **Business Operations** (`business/`) | Structures commercial proposals, independent audits, and delayed outcome reviews | Continues via direct Git/chat workflows ([QUICKSTART.md](../QUICKSTART.md)) |
| **Shared Operational Knowledge** | Version-controlled Markdown in Git acting as the human-owned source of truth | Remains intact, portable, and readable in any text editor |

---

## Core Architectural Principles

1. **Human ownership of consequential decisions**
   AI agents draft, verify, challenge, and prepare previews. Cockpit never auto-approves `Material` or `Critical` Decision Cards, overrides a controller `VETO`, commits external spend, or ships a production release without human action.

2. **Unified visibility across projects and workflows**
   A founder or engineering lead often oversees product code, client delivery repositories, and commercial operations simultaneously. Cockpit combines business health and engineering throughput without forcing them into the same workflow rules.

3. **Attention focused on exceptions and pending decisions**
   Healthy routine runs belong in collapsed summaries. Top-of-screen space is reserved for items waiting on a human: pending Decision Cards, due Outcome Reviews, retry-exhausted PRs, stale CI checks, and preview builds ready for production release.

4. **Direct links to authoritative source records**
   Every row in Cockpit links straight to the exact Git file (`EXAMPLE-pricing-pilot.md`), GitHub pull request (`PR #184` for `Issue #183` at full 40-char `head.sha`), CI log, or OpenHands conversation transcript. When a number looks surprising, one click opens the primary evidence.

5. **No unnecessary duplication of operational knowledge**
   Cockpit must not become a proprietary SaaS database that traps company context. If Cockpit caches state for fast rendering, that cache is disposable and reproducible from Git, GitHub, and runtime APIs.

6. **Replaceable interface and adapters**
   Because Cockpit reads standard files and APIs, the interface itself is swappable. A team can implement Cockpit as a static morning Markdown digest committed by cron, a terminal UI, a local single-binary web dashboard, or an Agent Canvas extension.

7. **Read-only by default**
   Ingestion adapters run with read-only credentials (`contents:read`, `pull_requests:read`, calendar read-only feeds). Dashboard rendering cannot accidentally mutate repositories or trigger agent runs.

8. **Explicit authorization for consequential actions**
   If an implementation adds write actions (such as approving a Decision Card or tagging a production release), those actions must use separate, explicitly scoped authorization flows that show the exact target SHA or diff being approved.

---

## Conceptual Dashboard Views

Cockpit separates daily executive focus from engineering pipeline telemetry through two primary views. See **[example-dashboard.md](example-dashboard.md)** for a complete synthetic rendering.

### 1. TODAY View (Executive & Operational Triage)

Designed for a two-minute morning check by the founder or operator:

- **Current priorities**: Top 1–3 active quarterly goals pulled directly from [business/company/OBJECTIVES.md](../business/company/OBJECTIVES.md) so daily fire-drills stay anchored to strategy.
- **Pending decisions**: Decision Cards in `Proposed` or `Challenged` status awaiting human adjudication, plus `Accepted` cards whose **Outcome Review Date** has arrived.
- **Meetings**: Today's calendar blocks paired with links to relevant role `STATE.md` files or active Decision Cards.
- **Business initiatives**: Status of active commercial pilots, campaigns, and client deliveries against deadlines.
- **Blockers**: Cross-domain exceptions requiring human intervention (for example, a controller `VETO`, an engineering PR that hit its retry cap, or a slip on a client dependency).
- **Financial indicators**: High-level guardrails from `SNAPSHOT.md` and finance exports (cash runway, monthly recurring/service revenue against target, gross margin floor, and month-to-date infrastructure + AI spend).

### 2. ENGINEERING View (Software Factory & Cost Telemetry)

Designed for supervising multi-repository AI-assisted software delivery:

- **Active development tasks**: Issues currently in Triage, in progress with a Developer station, or awaiting specification clarification.
- **Automation station status**: Health, last run timestamp, trigger mode (cron poll vs webhook), and error rate for `01-triage`, `02-developer`, `03-reviewer`, and `04-watchdog`.
- **Pull requests**: Open PRs across tracked repositories with branch, author identity, and retry counter (`attempt N of max`).
- **CI and review status**: Exact `head.sha` alignment showing whether Independent Reviewer approval and required non-empty CI checks match the latest commit.
- **Delivery readiness**: PRs merged or deployed to staging/preview environments awaiting human product acceptance and production release.
- **AI execution costs**: Token and USD spend per station, per repository, and per merged PR — making runaway retry loops immediately visible and confirming that deterministic stations like `04-watchdog` incur zero LLM cost.

---

## Potential Data Sources and Adapter Boundaries

When implementing a Cockpit view layer, distinguish clearly between **verified capabilities of external platforms** and **custom Cockpit adapter logic you must build**:

| Source System | Verified Existing Platform Capability | Custom Cockpit Reference Logic (Not Included Here) |
|---|---|---|
| **Operational Git Repo** (`business/`) | Standard Git CLI / REST file reads; YAML frontmatter or Markdown heading parsing of `SNAPSHOT.md`, `OBJECTIVES.md`, `STATE.md`, and `decisions/*.md` | Parser that extracts Decision Card statuses, tiers, and due `Outcome Review Date` fields into dashboard tables |
| **GitHub** (`development/`) | GitHub REST & GraphQL APIs for issues, pull requests, reviews, check suites, deployments, and branch protection status | Read-only aggregator that computes SHA freshness (`review.commit_id == pr.head.sha`) and delivery readiness across multiple repos |
| **OpenHands** (`integrations/openhands/`) | OpenHands agent-server and automation APIs exposing conversation status, automation run states (`PENDING`/`RUNNING`/`COMPLETED`/`FAILED`), and per-conversation usage metrics | Adapter that rolls up daily/monthly LLM spend by station tag and flags failed or retry-capped runs |
| **Calendar Systems** | Standard iCalendar (`.ics`) read-only feeds, CalDAV, Google Calendar API, or Microsoft Graph Calendar read endpoints | Morning joiner matching today's meetings to relevant repository context links |
| **Finance & Billing** | CSV/JSON read-only summaries exported from accounting tools, Stripe/bank read-only views, and LLM provider billing APIs | Threshold comparator highlighting variances against `business/finance/README.md` guardrails |

---

## Pragmatic Implementation Progression

Avoid over-engineering Cockpit before your underlying Markdown and Git habits are established:

1. **Stage 0 — No Cockpit UI (Day 1)**: Read `SNAPSHOT.md`, `OBJECTIVES.md`, `decisions/`, and GitHub PRs directly. Zero code to maintain.
2. **Stage 1 — Static Markdown Digest**: Run a scheduled deterministic script (no LLM required) that queries GitHub + local Markdown files once each morning and writes a single uncommitted or ephemeral `today.md` summary.
3. **Stage 2 — Read-Only Local Dashboard**: Serve `TODAY` and `ENGINEERING` views locally from read-only API adapters with deep links out to GitHub, OpenHands, and your Git host.
4. **Stage 3 — Scoped Action Gateways**: Add explicit human confirmation controls (for example, triggering a tagged release workflow) only where switching tabs creates measurable daily friction.
