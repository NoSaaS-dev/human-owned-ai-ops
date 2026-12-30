# Human-Owned AI Operations

**Own the knowledge. Swap the models. Keep the control.**

A practical open-source starter for running AI-assisted **software development** and **business management** on plain Markdown and Git — without locking your company's memory into proprietary SaaS tools, opaque chat histories, or unaccountable multi-agent committees.

Created by [Andrew Hanine](https://www.linkedin.com/in/andrii-ganin/) at [NoSaaS](https://nosaas.dev) · [MIT License](LICENSE) · v0.1

- **Try it in 5 minutes**: **[QUICKSTART.md](QUICKSTART.md)** — Draft your first structured synthetic Decision Card in any AI chat or local Git agent without deploying custom infrastructure.
- **Inspect a concrete failure & reset**: **[Pricing Pilot Decision Record (`DEC-2026-002`)](business/decisions/EXAMPLE-pricing-pilot.md)** — See how an offer that hit `44.4%` sales conversion failed its unit-economics floor (`44.89%` realized direct margin vs `60.0%` floor), triggered a `< 45%` escalation stop, and drove a `$4,500` scope reset (`DEC-2026-003`).

---

## The Problem

Teams adopting AI for engineering and company operations typically hit two failure modes:

1. **Chat amnesia and SaaS lock-in**: Operational context gets trapped across personal chat threads and proprietary SaaS memory tools. New sessions start cold, switching models breaks workflows, and you do not own your institutional memory.
2. **Unaccountable multi-agent committees**: Frameworks treat business decisions like code compilation — running permanent agent boards that debate in loops, consume tokens, manufacture consensus around untested assumptions, and blur human ownership.

## The Architectural Principle

Software engineering and business management have different feedback loops:

> **Code has a compiler. Management doesn't.**

| Dimension | Software Development (`development/`) | Business Management (`business/`) |
|---|---|---|
| **Verification signal** | Immediate within test coverage: compilers, tests, linters, type checks | Delayed and noisy: revenue, churn, realized delivery margin, market response |
| **Automation depth** | High: automated triage, coding, independent review, and CI gating | Selective: on-demand drafting, independent math checks, and pre-mortems |
| **Agent topology** | Event- or cron-driven pipeline stations with separated platform identities | Fresh, single-role sessions invoked on demand (3 Drivers, 2 Controllers) |
| **Debate / retry limit** | 1 initial attempt + max **2** automated remediation retries tied to exact SHAs | Maximum **1** consolidated revision after independent `PASS` / `CHALLENGE` / `VETO` |
| **Merge / commit gate** | Deterministic Watchdog script -> Preview -> human production release | Explicit human decision + scheduled 30/90-day Outcome Review Dates |
| **Rollback cost** | Low when migrations are additive (`git revert` / redeploy) | High once cash is spent, public prices change, or contracts are signed |

Both environments share **one human-owned foundation**: version-controlled Markdown files, progressive context loading, portable role instructions, replaceable models/runtimes (with platform permissions re-verified per runtime), and explicit authority boundaries.

---

## Architecture Overview

```mermaid
flowchart TB
    Owner([Human Owner / Founder])

    subgraph Cockpit["Human Control Layer — Cockpit (cockpit/)"]
        C1[TODAY View<br/>Priorities, Pending Decisions,<br/>Calendar, Blockers, Finance]
        C2[ENGINEERING View<br/>Tasks, Stations, PRs,<br/>CI/Review, Readiness, AI Costs]
    end

    subgraph Foundation["Shared Operational Knowledge (Git & Markdown)"]
        A[AGENTS.md<br/>Global Rules & Limits]
        I[INDEX.md<br/>Level 0 Router]
        H[(Git History<br/>Audit Trail & Past Revisions)]
    end

    subgraph Dev["Software Factory (development/) — Code Has a Compiler"]
        D1[Issue] --> D2[01 Triage]
        D2 --> D3[02 Developer]
        D3 --> D4[03 Independent Reviewer]
        D3 --> D5[CI Verification]
        D4 --> D6[04 Deterministic Watchdog]
        D5 --> D6
        D6 --> D7[Preview Acceptance]
        D7 --> D8([Human Production Release])
    end

    subgraph Biz["Business Operations (business/) — No Compiler"]
        B1[Business Question] --> B2[Driver Session<br/>Strategist / Production / Relations]
        B2 --> B3[6-Field Decision Card]
        B3 --> B4[Fresh Controller Session<br/>Finance Auditor / Devil's Advocate]
        B4 -->|PASS / CHALLENGE / VETO| B5([Human Owner Decision])
        B5 --> B6[Delayed Outcome Review]
        B6 -->|Evidence Patch| Foundation
    end

    Owner <-->|Read-only visibility &<br/>explicit authorization| Cockpit
    Cockpit -.->|Deep links to source records| Dev
    Cockpit -.->|Deep links to source records| Biz
    Cockpit -.->|Reads committed state| Foundation
    Foundation --> Dev
    Foundation --> Biz
```

### Human Control Layer (Cockpit)

As automated development pipelines and on-demand business roles scale across multiple repositories, human attention becomes the bottleneck. **[Cockpit](cockpit/README.md)** is the lightweight aggregation and decision-support layer that sits between the human owner and underlying operations:

- **Read-only by default, deep-linked to truth**: Cockpit aggregates exceptions, pending Decision Cards, PR readiness, calendar commitments, financial guardrails, and AI execution costs across **TODAY** and **ENGINEERING** views without duplicating source-of-truth records (see [cockpit/example-dashboard.md](cockpit/example-dashboard.md)).
- **Explicit human authorization**: Consequential actions — approving a `CHALLENGE`/`VETO` decision, authorizing budget spend, or triggering a production release — require explicit human confirmation against the authoritative Git or system record.

---

## Progressive Context Loading

> **AI doesn't need to remember everything. It needs to know where to look.**

Instead of dumping an entire company wiki into every prompt or relying on fuzzy vector search over stale chunks, agents navigate a three-level filesystem hierarchy defined in [AGENTS.md](AGENTS.md) and [INDEX.md](INDEX.md):

```mermaid
flowchart TD
    L0["Level 0: Essential Context<br/>AGENTS.md + INDEX.md<br/>SNAPSHOT.md (<=120 lines)<br/>OBJECTIVES.md<br/>Role CHARTER.md + STATE.md (<=80 lines)"]
    L1["Level 1: Domain Navigation<br/>Local domain README.md<br/>Nested indexes & baselines"]
    L2["Level 2: Task-Specific Knowledge<br/>Target Decision Card or Contract<br/>Referenced briefs<br/>On-demand git log / git show"]

    L0 -->|Follow INDEX.md route| L1
    L1 -->|Load only referenced artifacts| L2
```

- **Hard operational file caps**: `SNAPSHOT.md` is capped at **120 lines**; each role's `STATE.md` is capped at **80 lines**; routine session closeouts target **15 changed lines or fewer**. These are editorial discipline limits — keeping working state human-scannable and free of stale contradictions — rather than raw token budgets.
- **Explicit stopping rules**: Agents stop loading files as soon as sufficiency is met, and ask the human owner when an external fact is missing rather than guessing.

---

## What Is Included: Ready-to-Use vs Reference Architecture

We distinguish strictly between templates you can use immediately in any chat window and architectural specifications that require wiring into your own CI/CD and agent runtime.

| Path | Status | What You Get | Additional Implementation Needed |
|---|---|---|---|
| `AGENTS.md`, `INDEX.md`, `EVOLUTION.md` | **Ready to use** | Progressive context protocol, stopping rules, Git retrieval patterns, SAID loop | None — works immediately with any LLM |
| `business/company/`, `finance/`, `comms/` | **Ready to use** | Operational templates pre-filled with a cohesive synthetic company (*Northstar Relay Ltd.*) | Replace synthetic numbers with your private company data |
| `business/roles/*/` (5 roles) | **Ready to use** | `CHARTER.md` (with copy-paste prompts) and `STATE.md` for 3 Drivers and 2 Independent Controllers | None — works in web chat UIs or Git-capable agents |
| `business/decisions/` | **Ready to use** | Six-field Decision Card template, tier rules (`Routine`/`Material`/`Critical`), and complete pricing pilot lifecycle | None |
| `examples/` (4 walkthroughs) | **Ready to use** | End-to-end synthetic workflows across consulting, marketing, software delivery, and video production | None |
| `cockpit/` | **Reference architecture** | Human control layer specification (`TODAY` and `ENGINEERING` views, adapter principles, and synthetic dashboard) | Build or connect your own read-only UI/CLI adapters against GitHub, OpenHands, calendar, and finance sources |
| `development/` | **Reference architecture** | Engineering contract and station specifications (`Triage`, `Developer`, `Reviewer`, `Watchdog`) with transition table & pseudocode | Connect to your own Git host, CI workflows, branch protection, and deterministic Watchdog script |
| `integrations/openhands/` | **Integration guide** | Practical configuration guide for self-hosted [OpenHands](https://openhands.dev), scoped agent profiles, and automation triggers | Deploy OpenHands, verify workspace/secret isolation, configure credentials, and wire station runners |

---

## Get Started

Follow **[QUICKSTART.md](QUICKSTART.md)** to set up an independent private copy and produce a first synthetic Decision Card draft in five minutes (or complete the full multi-session controller review and local Git merge loop in ~15–20 minutes):

- **Path A**: Any AI chat interface (Claude, ChatGPT, Gemini, local web UIs) using the synthetic Markdown files — zero servers or Git setup required for your first trial draft.
- **Path B**: Any repository-aware coding agent with local Git commit handoffs between Driver, Controller, and Human Owner.

---

## Practical Examples

See how the same knowledge architecture handles four operational workflows (including files loaded, branches skipped, independent controller reviews, and persistent Git updates):

1. **[Evaluating a Consulting Service](examples/business-decision.md)** — Scoping, auditing, and revising a fixed-fee B2B diagnostic pilot (`Critical` aggregate commitment).
2. **[Planning a Marketing Campaign](examples/marketing-campaign.md)** — Turning positioning guidelines into a technical migration campaign under a hard budget cap.
3. **[Delivering a Software Feature](examples/software-development.md)** — Walking a webhook replay feature from GitHub issue (`#183`) through Triage, Developer (`PR #184`), Independent Reviewer + CI, Watchdog, Preview, and Human Release.
4. **[Producing an Educational Video](examples/video-production.md)** — Coordinating Production and Relations roles on a reproducible technical walkthrough within engineering capacity limits.

---

## OpenHands Integration Guide

All Markdown templates, role charters, and contracts in this repository are **text-portable across models and runtimes** (when switching runtimes or models, re-verify tool permissions, workspace/secret isolation, and output quality on the target stack).

NoSaaS uses [OpenHands](https://openhands.dev) ([OpenHands on GitHub](https://github.com/OpenHands/OpenHands)) in daily operations. OpenHands already publishes an official **[Software Factory Use-Case Guide](https://docs.openhands.dev/openhands/usage/use-cases/software-factory)** covering four-station GitHub automation. Our **[integrations/openhands/README.md](integrations/openhands/README.md)** complements the official guide by documenting:

- Verification requirements for workspace isolation, `profile_secret_scope_v1` secret scoping, and separated GitHub identities.
- How NoSaaS layers false-green CI checks, deterministic no-LLM Watchdog transition gates, staging previews, human production releases, business Decision Cards, and Cockpit views on top of OpenHands primitives.
- An explicit boundary table separating **native OpenHands features**, **deployment configuration**, and **custom NoSaaS operational conventions**.

*(Note: Human-Owned AI Operations is an independent open-source project by NoSaaS and is not affiliated with or officially endorsed by the OpenHands project.)*

---

## Limitations and Trade-Offs

- **Not an autonomous "self-running company"**: Business decisions require human judgment, explicit risk acceptance, and scheduled outcome reviews.
- **Prompts do not enforce security boundaries**: Markdown rules guide compliant agents; real safety requires Git branch protection, separated credentials, container isolation, and withholding production keys from agent sandboxes ([SECURITY.md](SECURITY.md)).
- **Requires editorial discipline**: Treating `SNAPSHOT.md` and `STATE.md` as append-only logs or skipping arithmetic/date checks degrades decision quality.
- **Reference specifications require local wiring**: `development/`, `cockpit/`, and `integrations/openhands/` provide architectural contracts and integration guides, not an installable SaaS package.
- **Not suited for high-volume transactional data**: Git and Markdown fit operational state, policies, contracts, and high-leverage decisions — not raw accounting ledgers, high-frequency CRM events, or customer PII.

---

## About NoSaaS

**NoSaaS — software you can truly own.**
*Free. Open source. AI-native. Yours to evolve.*

NoSaaS builds and documents practical architectures that help founders, engineering teams, agencies, and business owners own their software, operational knowledge, and unit economics instead of renting opaque SaaS black boxes. We follow the **SAID** principle (**Share — Adopt — Improve — Discover**; see [EVOLUTION.md](EVOLUTION.md)) to turn real operating lessons into portable open-source building blocks.

Learn more at **[NoSaaS (nosaas.dev)](https://nosaas.dev)**. Teams that want an independent architectural review of their own repository portability, agent permission boundaries, and verification gates can read about **[NoSaaS Advisory](https://nosaas.dev/#advisory)**.

---

## License and Contributing

- Licensed under the **[MIT License](LICENSE)** — free to use, modify, adapt in independent private copies, and redistribute.
- Contributions of generalized operational lessons, tighter verification checks, and failure-driven rule improvements are welcome; please read **[CONTRIBUTING.md](CONTRIBUTING.md)** and **[SECURITY.md](SECURITY.md)** before opening a pull request.
