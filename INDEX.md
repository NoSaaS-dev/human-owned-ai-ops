# Knowledge Index

This is the **Level 0 routing map** for `human-owned-ai-ops`. Keep this file short: link to domain entry points (Level 1 indexes), not every individual decision or historical record.

## Start Here

| Document | Audience | Purpose |
|---|---|---|
| [README.md](README.md) | Humans | Architectural overview, trade-offs, and starter scope |
| [QUICKSTART.md](QUICKSTART.md) | Humans & Agents | Five-minute setup for chat UIs or Git-capable agents |
| [AGENTS.md](AGENTS.md) | Agents & Humans | Global context-loading protocol, size caps, and authority boundaries |
| [EVOLUTION.md](EVOLUTION.md) | Humans & Agents | How operational rules evolve from outcomes (SAID principle) |

## Business Management (`business/`)

Use when making commercial, product, delivery, financial, or communication decisions where no automated compiler exists.

- **Domain Router (Level 1)**: [business/README.md](business/README.md)
- **Company Reality (Level 0 for business tasks)**:
  - [business/company/SNAPSHOT.md](business/company/SNAPSHOT.md) — Current team, product, capacity, and financial constraints (`<= 120 lines`)
  - [business/company/OBJECTIVES.md](business/company/OBJECTIVES.md) — Active quarterly goals, non-goals, and key metrics
- **Decision System (Level 1)**: [business/decisions/README.md](business/decisions/README.md)
  - [business/decisions/TEMPLATE.md](business/decisions/TEMPLATE.md) — Six-field Decision Card template
  - [business/decisions/EXAMPLE-pricing-pilot.md](business/decisions/EXAMPLE-pricing-pilot.md) — Complete lifecycle example (proposal, challenge, approval, review, superseding revision)
- **Financial Baselines (Level 1)**: [business/finance/README.md](business/finance/README.md)
- **Communications & Positioning (Level 1)**: [business/comms/README.md](business/comms/README.md)
- **On-Demand Expert Roles**:
  - Drivers (propose and plan):
    - [Strategist](business/roles/strategist/CHARTER.md) ([State](business/roles/strategist/STATE.md)) — Positioning, priorities, markets, and offers
    - [Production Director](business/roles/production-director/CHARTER.md) ([State](business/roles/production-director/STATE.md)) — Technical feasibility, capacity, and delivery plans
    - [Relations Director](business/roles/relations-director/CHARTER.md) ([State](business/roles/relations-director/STATE.md)) — Marketing, educational content, and external communications
  - Independent Controllers (verify and challenge in fresh sessions):
    - [Finance Auditor](business/roles/finance-auditor/CHARTER.md) ([State](business/roles/finance-auditor/STATE.md)) — Unit economics, budget caps, and financial assumption checks
    - [Devil's Advocate](business/roles/devils-advocate/CHARTER.md) ([State](business/roles/devils-advocate/STATE.md)) — Pre-mortems, tail risks, and opportunity cost analysis

## Software Development (`development/`)

Use when specifying, implementing, reviewing, and shipping software changes where deterministic tests and CI apply.

- **Domain Router (Level 1)**: [development/README.md](development/README.md) — Pipeline architecture (`Issue -> Triage -> Developer -> Reviewer + CI -> Watchdog -> Preview -> Human Release`)
- **Engineering Contract (Level 0 for dev tasks)**: [development/CONTRACT.md](development/CONTRACT.md) — Identity separation, SHA binding, false-green CI prevention, retry bounds, and release rules
- **Pipeline Stations (Level 1/2)**:
  - [01 — Triage](development/stations/01-triage.md)
  - [02 — Developer](development/stations/02-developer.md)
  - [03 — Independent Reviewer](development/stations/03-reviewer.md)
  - [04 — Watchdog](development/stations/04-watchdog.md)

## Human Control Layer (`cockpit/`)

Use when designing or inspecting the human-facing aggregation and decision-support layer across business operations and engineering pipelines.

- **Domain Router (Level 1)**: [cockpit/README.md](cockpit/README.md) — Cockpit reference architecture, principles, `TODAY` and `ENGINEERING` views, and source adapter boundaries
- **Synthetic Dashboard Illustration (Level 2)**: [cockpit/example-dashboard.md](cockpit/example-dashboard.md) — Realistic Markdown and Mermaid rendering of `TODAY` and `ENGINEERING` views for *Northstar Relay Ltd.*

## Runtime Integrations (`integrations/`)

Core knowledge stays plain Markdown and Git so you can change models and agent runtimes while re-verifying tool permissions and isolation on the target platform.

- **OpenHands Integration Guide (Level 1)**: [integrations/openhands/README.md](integrations/openhands/README.md)
  - [Agent Profiles & Runtime Isolation](integrations/openhands/agent-profiles.md)
  - [Automation Stations](integrations/openhands/automation-stations.md)
  - [End-to-End Example Workflow](integrations/openhands/example-workflow.md)

## Worked End-to-End Examples (`examples/`)

Synthetic walkthroughs showing exact files loaded, files excluded, role outputs, reviews, and repository diffs:

- [Evaluating a Consulting Service](examples/business-decision.md)
- [Planning a Marketing Campaign](examples/marketing-campaign.md)
- [Delivering a Software Feature](examples/software-development.md)
- [Producing an Educational Video](examples/video-production.md)

## Index Maintenance Rule

Do not add individual decision cards, campaign briefs, or sprint tickets to `INDEX.md`. Register new domain subdirectories here only when a new operational domain is created, and maintain leaf-file listings inside that domain's own `README.md`.
