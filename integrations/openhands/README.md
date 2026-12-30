# OpenHands Reference Implementation

This directory is a **configuration and architecture mapping guide** showing how to run **Human-Owned AI Operations** on **[OpenHands](https://openhands.dev)** ([GitHub: OpenHands/OpenHands](https://github.com/OpenHands/OpenHands)) — an open-source platform and SDK for AI software development agents. *(No executable OpenHands plugin package or runnable station bundle is shipped in v0.1.)*

> **Independence & attribution notice**:
> - The core knowledge architecture in this repository (plain Markdown, Git history, Decision Cards, role charters, and engineering contracts) is **model-independent and runtime-independent**. You can run it in any chat UI, local CLI agent, or custom script, and swap runtimes without migrating your knowledge base.
> - NoSaaS uses self-hosted OpenHands in its own daily operations and shares this configuration guide as a practical reference for the open-source community.
> - This repository is an independent NoSaaS project. It is **not** affiliated with, sponsored by, or officially endorsed by the OpenHands project or All Hands AI.

---

## Verified Official OpenHands Resources

Always consult primary OpenHands documentation for current installation flags, API schemas, and release updates:

- **Official GitHub Repository**: [https://github.com/OpenHands/OpenHands](https://github.com/OpenHands/OpenHands)
- **Official Website**: [https://openhands.dev](https://openhands.dev)
- **Documentation Home**: [https://docs.openhands.dev/overview/introduction](https://docs.openhands.dev/overview/introduction)
- **Self-Hosted / Local Setup**: [https://docs.openhands.dev/openhands/usage/run-openhands/local-setup](https://docs.openhands.dev/openhands/usage/run-openhands/local-setup)
- **Repository Skills & `AGENTS.md`**: [https://docs.openhands.dev/overview/skills](https://docs.openhands.dev/overview/skills)
- **Agent Canvas & Agent Profiles**: [https://docs.openhands.dev/openhands/usage/agent-canvas/agent-profiles](https://docs.openhands.dev/openhands/usage/agent-canvas/agent-profiles)
- **Automations (Cron & Event Triggers)**: [https://docs.openhands.dev/openhands/usage/automations/overview](https://docs.openhands.dev/openhands/usage/automations/overview)
- **Official OpenHands Software Factory Use Case**: [https://docs.openhands.dev/openhands/usage/use-cases/software-factory](https://docs.openhands.dev/openhands/usage/use-cases/software-factory)
- **Model Context Protocol (MCP)**: [https://docs.openhands.dev/overview/model-context-protocol](https://docs.openhands.dev/overview/model-context-protocol)
- **Software Agent SDK**: [https://docs.openhands.dev/sdk](https://docs.openhands.dev/sdk) ([GitHub: OpenHands/software-agent-sdk](https://github.com/OpenHands/software-agent-sdk))
- **Extensions & Plugins Catalog**: [https://github.com/OpenHands/extensions](https://github.com/OpenHands/extensions)

---

## Domain Index (Level 1)

| Document | Focus |
|---|---|
| [agent-profiles.md](agent-profiles.md) | Mapping engineering stations and on-demand business roles onto scoped OpenHands Agent Profiles, isolated sandboxes, and separated GitHub credentials |
| [automation-stations.md](automation-stations.md) | Implementing `01-triage`, `02-developer`, `03-reviewer`, and no-LLM `04-watchdog` using OpenHands Automations (cron polling vs signed webhooks) |
| [example-workflow.md](example-workflow.md) | End-to-end synthetic walkthrough combining on-demand Agent Canvas business sessions with automated OpenHands engineering runs |

---

## Why OpenHands Fits Human-Owned Operations

1. **Self-hosted control**: You can run OpenHands on your own Linux workstation or private server with Docker sandbox isolation, keeping your private operational Git checkout and API secrets under your infrastructure control.
2. **Model freedom**: OpenHands decouples the agent runtime from the LLM provider. You can route `01-triage` to a fast, low-cost model, `02-developer` to a frontier coding model, and `03-reviewer` to a different model family to reduce correlated blind spots — without changing a single line of your Markdown charters.
3. **Native `AGENTS.md` loading**: OpenHands automatically loads root `AGENTS.md` repository instructions when a workspace opens, hooking directly into our **Level 0** progressive context protocol ([../../AGENTS.md](../../AGENTS.md)).
4. **Scoped Agent Profiles & Secrets**: Separate profiles allow strict least-privilege credential scoping (`GITHUB_DEV_TOKEN` vs `GITHUB_REVIEWER_TOKEN`), enforcing [../../development/CONTRACT.md](../../development/CONTRACT.md) identity separation at the runtime boundary.
5. **Both LLM and No-LLM Automation Runners**: OpenHands Automations can launch full agent conversations *or* run deterministic Python/shell scripts (`script` runner / custom tarball) that consume zero LLM tokens — ideal for [../../development/stations/04-watchdog.md](../../development/stations/04-watchdog.md).

---

## Architectural Boundary Matrix: What Comes From Where

To avoid confusion when adopting or troubleshooting this stack, keep these five layers distinct:

| Layer | Examples | Verification & Ownership |
|---|---|---|
| **1. Publicly Documented OpenHands Features** | Docker-sandboxed agent runs; `AGENTS.md` & `.agents/skills/` loading; Agent Profiles (`profile_secret_scope_v1` secret scoping with `All secrets` / `None` / `Selected` modes); Automations (cron & event triggers); official 4-automation **[Software Factory](https://docs.openhands.dev/openhands/usage/use-cases/software-factory)** pattern (`triage`, `developer`, `reviewer`, `watchdog` with current-revision verification); Agent Canvas UI; MCP; Software Agent SDK | Verified in public OpenHands docs (`https://docs.openhands.dev`) |
| **2. Deployment / Version-Dependent Runtime Contracts** | Specific automation plugin schema versions (such as `openhands.automation.plugin.v1`), Agent Server advertisement of `profile_secret_scope_v1`, callback/KV env vars (`AUTOMATION_CALLBACK_URL`, `AUTOMATION_KV_TOKEN`) | Verify against your deployed OpenHands version (`/api/automation/v1/capabilities` & profile editor); **fail closed** if unavailable |
| **3. Your Operator Configuration Choices** | Self-hosted Docker vs cloud; setting profile secrets explicitly to `Selected` / `None` (never default `All secrets`) and disabling model switching & sub-agents on factory profiles; 15-minute cron polling vs signed GitHub webhooks; distinct GitHub bot accounts; branch protection | Your infrastructure / security setup |
| **4. NoSaaS-Specific Rules & Integration Guide Boundaries** | Stopping Watchdog at **Preview (`preview-ready`) + Human Product Acceptance & Release** (never auto-merging to production); 4-SHA model (`head`/`base`/`tested`/`preview`) + per-suite non-zero false-green CI manifest check + human approval on `.github/workflows/`; 6-field Decision Cards, 1-round controller challenge cap, and [Cockpit](../../cockpit/README.md) governance layer *(integration guide only — no runnable plugin bundle shipped here)* | Documented as reference architecture in `NoSaaS-dev/human-owned-ai-ops` |
| **5. Portable Architectural Principles** | *"Code has a compiler; management doesn't"*; progressive filesystem context (`Level 0/1/2`); `120`/`80`-line state caps; separated proposer and controller sessions; human accountability and delayed outcome reviews | Portable across **any** AI runtime, CLI tool, or chat interface |

---

## Two Operating Modes in OpenHands

```mermaid
flowchart TB
    subgraph SelfHosted["Self-Hosted OpenHands Deployment"]
        subgraph Interactive["Mode 1: On-Demand Business Sessions (Agent Canvas)"]
            S1[Fresh Conversation 1<br/>Driver Role + Ops Repo]
            S2[Fresh Conversation 2<br/>Controller Role + Ops Repo]
        end

        subgraph Automated["Mode 2: Automated Engineering Stations (Automations Service)"]
            A1[01 Triage<br/>Conversation / Plugin Run]
            A2[02 Developer<br/>Isolated Sandbox + Dev Bot PAT]
            A3[03 Reviewer<br/>Isolated Sandbox + Review Bot PAT]
            A4[04 Watchdog<br/>Deterministic Python Script, 0 LLM Tokens]
        end
    end

    OpsRepo[(Private Operations Git Repo<br/>AGENTS.md + business/)] <--> Interactive
    CodeRepo[(Product / Client GitHub Repo<br/>AGENTS.md + Code + CI)] <--> Automated
    Human([Human Owner]) -->|Starts fresh session &<br/>approves Decision Cards| Interactive
    Human -->|Reviews previews &<br/>cuts production releases| CodeRepo
```

1. **On-Demand Business Management**: Do **not** schedule autonomous background cron jobs to make business strategy decisions. Open a fresh interactive OpenHands conversation against your private operational repository when a concrete question arises, tell the agent which role `CHARTER.md` to load, and close the session once the Decision Card or independent audit diff is committed on a branch.
2. **Event- or Cron-Driven Software Delivery**: Configure OpenHands Automations against your code repositories using separated Agent Profiles (`agent-profiles.md`) and bounded station triggers (`automation-stations.md`).
