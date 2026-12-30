# Operational Evolution and the SAID Loop

Static playbooks decay. Prompts that look smart on day one drift out of alignment as your product, team capacity, unit economics, and failure modes change.

In Human-Owned AI Operations, organizational memory improves through **observed real-world outcomes** recorded in Git — not through hidden model fine-tuning, opaque SaaS memory stores, or autonomous self-rewriting agents.

> **Scope note**: This repository does **not** include an autonomous "Evolution Engine" that rewrites your operating rules unattended. Allowing an AI system to modify its own authority boundaries or financial thresholds without human approval removes accountability. Every rule update described here is triggered by real evidence and merged by a human owner.

---

## The Internal Improvement Loop

Operational rules evolve through a four-step cycle anchored on committed artifacts:

```mermaid
flowchart TD
    A[1. Execute Work<br/>Decision Card or PR] --> B[2. Observe Outcome<br/>Scheduled Review or Post-Mortem]
    B --> C[3. Isolate Root Cause<br/>Missing Check or Weak Boundary]
    C --> D[4. Human-Approved Patch<br/>Small Git Commit to Charter or Contract]
    D --> A
```

1. **Execute under current rules**: Roles draft Decision Cards (`business/`) or stations deliver pull requests (`development/`) using the committed charters and contracts.
2. **Measure delayed outcomes**: Every approved Decision Card carries an **Outcome Review Date** (typically 30–90 days out). Engineering incidents and escaped regressions trigger post-mortems against `development/CONTRACT.md`.
3. **Separate one-off noise from structural gaps**: For noisy commercial forecasts, avoid rewriting a charter after one minor variance — wait until a blind spot recurs. For a high-severity safety, security, or `< 45%` margin-threshold breach, patch the missing guardrail immediately without waiting for a second failure.
4. **Patch the instruction in Git**: Propose a small, focused diff (often 3–10 lines) to the relevant `CHARTER.md`, `TEMPLATE.md`, or `CONTRACT.md`. Review and merge it like production code.

### Anti-Bloat Rule for Evolution

When adding a new check to a `CHARTER.md` or `CONTRACT.md`, avoid turning the document into a 500-line graveyard of past mistakes. Merge related checks, tighten vague wording into specific verifiable rules, and rely on `git log -p` to preserve the historical backstory.

---

## The NoSaaS SAID Principle

Organizations face a tension between learning from peers and protecting private competitive context. NoSaaS resolves this through **SAID**:

### Share — Adopt — Improve — Discover

| Phase | Where It Happens | What Moves | What Stays Private |
|---|---|---|---|
| **Share** | Public open-source repo | Clean role charters, decision templates, engineering contracts, synthetic examples | Everything confidential |
| **Adopt** | Your private Git copy | You clone the public starter into a private repo and populate `SNAPSHOT.md` and `OBJECTIVES.md` | Your numbers, team, margins, clients, roadmap |
| **Improve** | Your private Git copy | Outcome reviews expose gaps; you tighten charters, audit checklists, and station contracts | Specific commercial failures, client names, financial results |
| **Discover** | Upstream PRs & community | You generalize proven structural improvements and contribute them upstream (or pull new upstream patterns) | Private implementation scripts, internal URLs, real business data |

### How to Generalize a Private Lesson for Upstream Contribution

Before contributing an operational improvement back to a public repository:

1. **Extract the structural rule**: Keep the check (for example, *"Require explicit support-hour reserve calculation on fixed-fee offers"*).
2. **Strip private specifics**: Remove client names, internal hourly rates, revenue targets, and repository links.
3. **Illustrate with synthetic context**: If the rule needs an example, express it using the synthetic **Northstar Relay Ltd.** baseline or clearly labeled fictional numbers.

---

## Concrete Example: Tightening a Role Rule After a Recurring Failure

*(Synthetic example based on Northstar Relay Ltd.)*

### 1. Observed Operational Failure

Across Q2 and Q3 2026, Northstar Relay ran two fixed-price service offers (`DEC-2026-001`, an early custom migration package, and `DEC-2026-002`, the `$3,500` Production Setup pilot documented in [business/decisions/EXAMPLE-pricing-pilot.md](business/decisions/EXAMPLE-pricing-pilot.md)):

- Initial drafts modeled direct gross margins above `60%` by counting mostly infrastructure build hours (`DEC-2026-001` had zero handover reserve; `DEC-2026-002` added only a `3.0h` reserve after controller challenge).
- At their outcome reviews, realized direct gross margins landed at **`41.2%`** (`DEC-2026-001`) and **`44.89%`** (`DEC-2026-002`, `n = 3` completed setups — `39.09%` when allocating one-time template hours).
- Root cause in both reviews: scoping underestimated **post-cutover client onboarding and Slack troubleshooting** during weeks 1–2 after launch (`8.5 hours` mean actual handover Q&A per completed client in `DEC-2026-002`).

### 2. Why Ad-Hoc Reminders Failed

Telling an AI chat *"remember to include post-launch support hours next time"* works for one conversation and disappears in the next session. Because roles run in fresh sessions, persistent behavior requires patching the committed instruction file and updating `business/finance/README.md` with the observed `8.5h` uncapped / `5.0–6.0h` capped handover baseline.

### 3. Proposed Rule Patch (Git Diff)

Alongside superseding the `$3,500` pilot with `DEC-2026-003` (`$4,500` + explicit 14-day / 6-hour handover cap), the founder merged a 3-line addition to `business/roles/finance-auditor/CHARTER.md`:

```diff
--- a/business/roles/finance-auditor/CHARTER.md
+++ b/business/roles/finance-auditor/CHARTER.md
@@ -14,6 +14,9 @@
 - Recompute unit economics, gross margins, and breakeven conversion thresholds independently from raw inputs in `finance/README.md`.
 - Check delivery estimates against empirical historical medians in `finance/README.md`, flagging optimistic best-case assumptions.
+- For any fixed-fee service, setup package, or pilot offer, verify that delivery cost includes an explicit
+  post-delivery support and client-handover reserve (minimum 20% of build hours unless historical data
+  in `finance/README.md` justifies a lower figure). Issue a `CHALLENGE` if omitted.
```

Commit message:

```text
Tighten Finance Auditor check for post-delivery support reserve

Outcome reviews on DEC-2026-001 (41.2% direct margin) and DEC-2026-002
(44.89% direct margin across 3 completed setups) showed 8.5 hours mean
post-cutover Q&A eroding fixed-fee margins below our 60% floor and 45%
escalation threshold. Require >=20% handover reserve or empirical baseline.
```

### 4. Verification and Upstream Sharing

1. **Local verification**: When the founder later ran a fresh Finance Auditor session on the initial draft of `DEC-2026-005` (`$4,000` Technical Webhook Evidence Readiness Assessment, [examples/business-decision.md](examples/business-decision.md)), the 3-line rule caught the under-budgeted `2.0h` readout reserve (`16.7% < 20%`) and issued `CHALLENGE`.
2. **Human approval**: The founder merged the charter patch into the private operations repository.
3. **SAID upstream contribution**: The generalized rule (*require an explicit handover/support reserve on fixed-fee service proposals*) contained zero confidential client data and could be shared from a clean public branch without exposing Northstar's private ledger.

---

## Governance Rules for Updating Operating Doctrine

To keep evolution trustworthy:

1. **Separate execution from doctrine changes**: A Driver session proposing a marketing campaign must not simultaneously edit `CHARTER.md` to weaken review thresholds.
2. **Cite operational evidence**: Every commit touching `AGENTS.md`, `*/CHARTER.md`, `business/decisions/TEMPLATE.md`, or `development/CONTRACT.md` should reference the outcome review, post-mortem, or recurring friction that motivated it.
3. **Review quarterly**: Once per quarter, audit `SNAPSHOT.md`, `OBJECTIVES.md`, and role `STATE.md` files to prune obsolete constraints and verify all files remain within their operational line caps.
