# Quickstart Guide

You do not need custom servers, vector databases, or orchestration frameworks to use Human-Owned AI Operations. The business management workflow runs on plain Markdown files in any AI chat interface or any Git-capable coding agent.

- **5-minute milestone**: Produce your first six-field **synthetic Decision Card draft** (with explicit facts vs assumptions and a pre-committed kill condition) using the ready-made *Northstar Relay* dataset included in this starter.
- **Full governance loop (~15–20 minutes)**: Run separate fresh controller audits (`Finance Auditor` and `Devil's Advocate`), consolidate at most one revision, and record a committed **Human Owner** decision.

---

## Step 0: Safe Start and Data Privacy

> **Privacy check before adding real business data**:
> 1. **Use synthetic data first**: Run your first trial exercise below on the fictional *Northstar Relay* files as shipped — zero confidential data required.
> 2. **Create an independent private copy (not a public fork)**: On GitHub, forks of a public repository remain public. Always detach the public remote and verify your new repository is marked **Private** on your Git host before committing real company numbers.
> 3. **Verify AI provider policy**: A private Git repository does not control what happens inside an external model API or web chat. Before uploading real company files to any external LLM service, confirm your organization authorizes sharing confidential data with that provider and verify its data-retention and training settings (see [SECURITY.md](SECURITY.md)).

### Option 1: Zero-Git ZIP Start (Fastest for Web Chat UIs)

Download and extract the starter release ZIP into a new local folder. Because every file inside uses synthetic *Northstar Relay* figures, you can jump straight to [Path A](#path-a-any-ai-chat-interface) without configuring Git.

### Option 2: Independent Private Git Copy (Local or Private Team Remote)

Run this chained command so that if `git clone` fails or the `my-company-ops` folder already exists, execution halts immediately without touching any surrounding directory or deleting `.git` history:

```bash
git clone --origin upstream https://github.com/NoSaaS-dev/human-owned-ai-ops.git my-company-ops && \
cd my-company-ops && \
git remote remove upstream && \
git remote -v
```

Confirm `git remote -v` prints **no remotes** before editing any files with private company information.

When you are ready to push to a team Git host:

1. Create a new empty **Private** repository on your Git host (for example, `your-org/ops-hq`).
2. Verify on the host UI (or via `gh repo view your-org/ops-hq --json isPrivate`) that visibility is **Private** *before* pushing:

```bash
git remote add origin git@github.com:your-org/ops-hq.git && \
git remote -v && \
git push -u origin main
```

---

## Choose Your Onboarding Path

- **[Path A: Any AI Chat Interface](#path-a-any-ai-chat-interface)** — Claude, ChatGPT, Gemini, or a local web UI (Open WebUI, LM Studio) by attaching Markdown files directly.
- **[Path B: Repository-Aware AI Agent with Local Git](#path-b-repository-aware-ai-agent-with-local-git)** — OpenHands, CLI coding agents, or IDE agents operating on a local Git checkout with verified commit handoffs.

---

## Path A: Any AI Chat Interface

### 1. Five-Minute First Draft (Session 1 — Strategist)

Open a **new chat conversation** and attach these nine Markdown files together (drag-and-drop as one batch so all Level 0 + Level 1 tier and financial rules are present):

1. `AGENTS.md`
2. `INDEX.md`
3. `business/company/SNAPSHOT.md`
4. `business/company/OBJECTIVES.md`
5. `business/finance/README.md`
6. `business/decisions/README.md`
7. `business/decisions/TEMPLATE.md`
8. `business/roles/strategist/CHARTER.md`
9. `business/roles/strategist/STATE.md`

Paste this prompt:

```text
Act as the Strategist defined in business/roles/strategist/CHARTER.md, following AGENTS.md.

We are considering testing a privately quoted, fixed-price "48-Hour Webhook Reliability
Audit" ($2,500) as a capped 2-client time-boxed pilot to convert open-source users into
$4,500 Production Setup clients this quarter. SLA boundary: permanent public pricing and
standard contract templates remain unchanged; "48 hours" is a best-effort calendar
turnaround target starting only after client read-only config prerequisites are received,
with zero uptime guarantee or financial service-credit penalty.

1. Check fit against SNAPSHOT.md constraints, OBJECTIVES.md non-goals, and finance/README.md
   ($100/hr labor rate, 1.5% blended payment fee, >=60.0% standalone direct gross margin floor,
   and >=20% handover/support reserve). Do NOT invent empirical delivery hours for this new
   offer — calculate the maximum allowable hours per client for >=60% margin and record our
   estimated build + readout hours explicitly as a numbered unverified assumption.
2. Classify the Decision Tier (`Routine`, `Material`, or `Critical`) using aggregate total
   pilot hours, spend, and the temporary non-penalty SLA boundary from decisions/README.md.
3. Draft `DEC-2026-008` using TEMPLATE.md (all six core fields, separated verified facts vs
   assumptions, and two rejected alternatives). Leave `Independent Review` and `Human Decision`
   blank.
4. Draft a <=15-line closeout diff for business/roles/strategist/STATE.md.
```

**5-minute success check**: You now have a complete `Draft` Decision Card (`DEC-2026-008`) showing that `$2,500` (`$2,462.50` net) permits at most **`9.85` direct internal hours per client** (`<= 19.7h` aggregate across a 2-client **`Material`** pilot with zero permanent price/penalty-SLA change) to clear `60.0%` gross margin, with unmeasured delivery time flagged as an explicit assumption and `Human Decision` left empty. Save this draft text as `DEC-2026-008-draft-v1.md`.

### 2. Independent Controller Reviews (Full Loop — Separate Fresh Chats)

Run **one controller per fresh chat window** against the **exact same `DEC-2026-008-draft-v1.md`** so neither controller sees the other's verdict or the Strategist's chat history:

- **Session 2 — Finance Auditor (Mandatory for any commercial/budget proposal)**:
  Open a new chat and attach `AGENTS.md`, `INDEX.md`, `business/company/SNAPSHOT.md`, `business/company/OBJECTIVES.md`, `business/finance/README.md`, `business/decisions/README.md`, `business/roles/finance-auditor/CHARTER.md`, `business/roles/finance-auditor/STATE.md`, and `DEC-2026-008-draft-v1.md`.
  ```text
  Act as the Finance Auditor defined in business/roles/finance-auditor/CHARTER.md,
  following AGENTS.md. Audit DEC-2026-008-draft-v1.md independently against
  business/company/SNAPSHOT.md, business/company/OBJECTIVES.md,
  business/finance/README.md, and business/decisions/README.md.
  Recompute net revenue, all-role labor hours, >=20% handover reserve, standalone direct
  gross margin (blended follow-on deal margin cannot excuse a sub-60% standalone offer),
  and aggregate tier thresholds.
  Return only the `### Finance Auditor Review` block (`PASS`, `CHALLENGE`, or `VETO`) and
  a <=15-line closeout diff for business/roles/finance-auditor/STATE.md.
  ```

- **Session 3 — Devil's Advocate (Recommended for `Material`, mandatory alongside Finance Auditor for `Critical`)**:
  Open a separate new chat and attach `AGENTS.md`, `INDEX.md`, `business/company/SNAPSHOT.md`, `business/company/OBJECTIVES.md`, `business/comms/README.md`, `business/decisions/README.md`, `business/roles/devils-advocate/CHARTER.md`, `business/roles/devils-advocate/STATE.md`, and the same unmodified `DEC-2026-008-draft-v1.md`.
  ```text
  Act as the Devil's Advocate defined in business/roles/devils-advocate/CHARTER.md,
  following AGENTS.md. Stress-test DEC-2026-008-draft-v1.md with a 60-day pre-mortem
  (calendar 48-hour SLA trap when client prerequisites lag, founder sales bandwidth, and
  business/comms/README.md forbidden claims).
  Return only the `### Devil's Advocate Review` block (`PASS`, `CHALLENGE`, or `VETO`) and
  a <=15-line closeout diff for business/roles/devils-advocate/STATE.md.
  ```

### 3. Single Consolidated Revision and Human Decision

Paste both controller blocks into `DEC-2026-008`. Remember verdict precedence: **`VETO > CHALLENGE > PASS`** (a `PASS` never cancels a `VETO`). If `CHALLENGE` was issued, make **at most one consolidated revision** to the card fields, then fill in `## Human Decision` yourself (`Approved`, `Approved with modifications`, or `Rejected`) with the required **Outcome Review Date(s)**.

---

## Path B: Repository-Aware AI Agent with Local Git

When using an agent with local filesystem and Git access (such as [OpenHands](integrations/openhands/README.md) or a local CLI agent), **every handoff between sessions must pass through a local Git commit** so untracked files are never lost and both controllers audit the exact same immutable SHA.

### 1. Draft and Commit Proposal on a Branch (Session 1 — Strategist)

Start a fresh agent session in your independent local repository copy and paste:

```text
Read AGENTS.md and INDEX.md, then load the required Level 0 files for Strategist
(SNAPSHOT.md, OBJECTIVES.md, strategist/CHARTER.md, strategist/STATE.md) plus Level 1
domain files (decisions/README.md, decisions/TEMPLATE.md, finance/README.md). Skip
development/ and unrelated role STATE.md files.

Task:
1. Create branch `proposal/dec-2026-008-reliability-audit`.
2. Evaluate a capped 2-client time-boxed pilot of a privately quoted "48-Hour Webhook
   Reliability Audit" ($2,500; permanent public pricing and standard contracts unchanged;
   48h best-effort calendar turnaround target starts only after client read-only config
   prerequisites arrive, with zero uptime guarantee or financial penalty SLA). Compute max
   allowable all-role hours for >=60.0% standalone direct gross margin (1.5% payment fee,
   $100/hr labor, >=20% handover reserve), keep unmeasured hours as explicit assumptions,
   classify tier by aggregate pilot hours and temporary non-penalty SLA scope, and write
   `business/decisions/DEC-2026-008-reliability-audit.md` leaving `Independent Review`
   and `Human Decision` empty.
3. Update `business/roles/strategist/STATE.md` (<=15 changed lines, <=80 lines total).
4. Stage ONLY those two files, verify with `git diff --cached --stat`, commit locally with
   message "Propose DEC-2026-008 48-hour reliability audit pilot", and print `git rev-parse HEAD`
   as `DRAFT_SHA`. Do not merge or push.
```

Record the printed `DRAFT_SHA` (for example, `b4f91e2...`).

### 2. Run Separate Fresh Controller Sessions Against `DRAFT_SHA`

Run **two separate fresh agent sessions** so each controller inspects the committed `DRAFT_SHA` independently without seeing the other controller's review:

- **Session 2 (Finance Auditor — Fresh Read-Only Audit Against `DRAFT_SHA`)**:
  ```text
  Read AGENTS.md and INDEX.md. Load business/company/SNAPSHOT.md,
  business/company/OBJECTIVES.md, business/finance/README.md,
  business/decisions/README.md, business/roles/finance-auditor/CHARTER.md, and
  business/roles/finance-auditor/STATE.md, then inspect the target card at committed
  revision <PASTE_DRAFT_SHA> via:
  `git show <PASTE_DRAFT_SHA>:business/decisions/DEC-2026-008-reliability-audit.md`

  Operate strictly as Finance Auditor. Do NOT modify files in the working tree so the
  tree stays clean for Session 3. Output ONLY your structured `### Finance Auditor Review`
  Markdown block (`PASS`, `CHALLENGE`, or `VETO` with step-by-step math) and your proposed
  <=15-line closeout diff for `business/roles/finance-auditor/STATE.md`.
  ```

- **Session 3 (Devil's Advocate — Fresh Read-Only Audit Against `DRAFT_SHA`)**:
  ```text
  Read AGENTS.md and INDEX.md. Load business/company/SNAPSHOT.md,
  business/company/OBJECTIVES.md, business/comms/README.md,
  business/decisions/README.md, business/roles/devils-advocate/CHARTER.md, and
  business/roles/devils-advocate/STATE.md, then inspect the target card at committed
  revision <PASTE_DRAFT_SHA> via:
  `git show <PASTE_DRAFT_SHA>:business/decisions/DEC-2026-008-reliability-audit.md`

  Operate strictly as Devil's Advocate (do not ask for or inspect the Finance Auditor
  verdict). Do NOT modify files in the working tree. Output ONLY your structured
  `### Devil's Advocate Review` Markdown block (`PASS`, `CHALLENGE`, or `VETO`) and your
  proposed <=15-line closeout diff for `business/roles/devils-advocate/STATE.md`.
  ```

### 3. Record Verdicts, Optional Single Revision, Human Decision, and Clean Merge

Record both unmodified controller blocks under `## Independent Review` in `business/decisions/DEC-2026-008-reliability-audit.md`, apply their `STATE.md` closeouts, and stage those exact files explicitly:

```bash
git add business/decisions/DEC-2026-008-reliability-audit.md \
  business/roles/finance-auditor/STATE.md \
  business/roles/devils-advocate/STATE.md && \
git diff --cached --stat && \
git commit -m "Add independent controller reviews for DEC-2026-008"
```

*(If either controller issued `CHALLENGE`, run at most **one** consolidated Strategist revision commit on the branch; if either issued `VETO`, escalate directly to the Human Owner — `VETO` overrides `PASS`.)*

Finally, open `business/decisions/DEC-2026-008-reliability-audit.md` yourself, fill in `## Human Decision` (`Approved with modifications` or `Rejected`) and the **Outcome Review Date(s)**, update the active registry table in `business/decisions/README.md` if accepted, then stage, commit, merge locally, and inspect the committed `## Human Decision` section on `main`:

```bash
git add business/decisions/DEC-2026-008-reliability-audit.md business/decisions/README.md && \
git diff --cached --stat && \
git commit -m "Record human decision on DEC-2026-008" && \
git checkout main && \
git merge --no-ff proposal/dec-2026-008-reliability-audit -m "Merge DEC-2026-008 decision record" && \
git status --short && \
git show main:business/decisions/DEC-2026-008-reliability-audit.md | sed -n '/^## Human Decision/,$p'
```

When `git status --short` outputs nothing and the `git show` command prints your completed `## Human Decision` block from `main`, your audit trail is permanently versioned.

---

## Customizing for Your Own Business

Before using your private copy for real operational decisions, replace **all** synthetic *Northstar Relay* references across these locations:

1. **Company truth**: Replace [business/company/SNAPSHOT.md](business/company/SNAPSHOT.md) (`<= 120 lines`) and [business/company/OBJECTIVES.md](business/company/OBJECTIVES.md) with your actual team, capacity splits, products, quarterly targets, and non-goals.
2. **Domain baselines**: Replace [business/finance/README.md](business/finance/README.md) (loaded hourly cost rates, margin floors, cash reserve thresholds, tier dollar/hour cutoffs) and [business/comms/README.md](business/comms/README.md) (positioning, proof standards, forbidden claims).
3. **Role charters & states**:
   - Reset all five `business/roles/*/STATE.md` files (`<= 80 lines` each) to your real active priorities.
   - Review `business/roles/*/CHARTER.md` and adjust any Northstar-specific policy thresholds (such as the `20%` service handover reserve or `$75`/`$100` role cost examples) to match your `finance/README.md`.
4. **Decision index**: Clear the synthetic *Northstar Relay* rows from the active registry table in [business/decisions/README.md](business/decisions/README.md) (keep `TEMPLATE.md`, and archive or delete `EXAMPLE-pricing-pilot.md` once your team understands the format).
5. **Engineering & runtime setup (optional)**: When ready to wire automated software delivery or unified visibility, consult [development/README.md](development/README.md), [cockpit/README.md](cockpit/README.md), and [integrations/openhands/README.md](integrations/openhands/README.md).
