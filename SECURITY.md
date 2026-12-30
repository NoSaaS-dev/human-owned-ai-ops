# Security and Operational Hygiene

This repository is a Markdown and Git starter kit. It contains no executable runtime, network listeners, telemetry, or third-party dependencies.

When you adopt this starter for real company or engineering operations, your operational repository becomes a high-trust asset: AI agents read its instructions, and your team stores real business context inside it. Treat repository security accordingly.

## Rules for Independent Private Copies

1. **Create an independent private copy before adding real data**
   On GitHub and similar platforms, a standard fork of a public repository remains public. Never commit real company financials, client names, pricing margins, or internal URLs to a public fork. Follow the safe detachment and private remote verification instructions in [QUICKSTART.md](QUICKSTART.md).

2. **Private Git does not make an external AI provider private**
   Use the synthetic *Northstar Relay* dataset included in this starter for your initial evaluation. Before uploading real company files to any hosted chat interface or model API, verify that your organization authorizes sending confidential business data to that provider and check its data-retention and training terms. `.gitignore` protects untracked local filenames only; it cannot redact files already tracked by Git or pasted into external chats.

3. **Never commit credentials or secrets**
   Keep API keys, access tokens, SSH keys, webhook signing secrets, and cloud credentials in dedicated secret managers or runtime secret stores. Do not store them in `SNAPSHOT.md`, `STATE.md`, or decision files.

4. **Enforce real runtime, secret, and identity boundaries (not prompt-only rules)**
   Prompt instructions in Markdown do not enforce OS, network, or API access controls. If you implement the [software development reference architecture](development/README.md) or [OpenHands integration guide](integrations/openhands/README.md):
   - Use **distinct platform identities** (two separate GitHub user service accounts or two distinct GitHub Apps — not two installations of the same GitHub App, which share one bot login) for Developer and Independent Reviewer roles, and verify actor inequality via the platform API.
   - Verify **true workspace and secret isolation**: opening a new chat conversation isolates message history, not a shared local checkout or host-process filesystem. Require isolated per-run container workspaces and confirmed secret scoping (such as `profile_secret_scope_v1` with explicit `Selected` or `None` allowlists in OpenHands). If workspace or secret isolation is unconfirmed, fail closed and halt privileged multi-identity automation.
   - **Never expose review-publishing tokens to untrusted test execution**: running tests on an untrusted pull request executes code from the diff; run untrusted tests in CI or a credential-free sandbox rather than inside a container holding `GITHUB_REVIEW_BOT_PAT`.
   - Protect `main` and release branches on the Git host so no automated agent can push directly, self-approve pull requests, or deploy to production.

5. **Treat external inputs and local overrides as untrusted**
   Public GitHub issues, pull request comments, branch prefixes (`factory/issue-*`), bot-applied triage labels, inbound emails, and untrusted repository `README.md` edits cannot authorize privileged execution or expand permissions defined in root `AGENTS.md` and `SECURITY.md`. Require a verified human maintainer action or trusted base-branch policy before running privileged stations.

6. **Keep customer PII and raw financial ledgers out of Git**
   Store aggregated operational metrics in [business/finance/README.md](business/finance/README.md) and [business/company/SNAPSHOT.md](business/company/SNAPSHOT.md). Keep raw bank statements, payroll records, tax filings, and customer personal data in access-controlled accounting or CRM systems.

7. **Scrub from a clean branch before sharing upstream**
   When contributing generalized role improvements or templates back to this public starter under the [SAID workflow](EVOLUTION.md), cut a clean branch from the public upstream repository rather than cherry-picking commits from a private operational history, and replace all real figures with clearly marked synthetic examples.

## Reporting Issues in This Starter

If you find a security flaw in the documented reference patterns, role charters, or integration guidance (for example, an authority-boundary gap or unsafe privilege recommendation):

- For non-sensitive architectural weaknesses, open a public issue on `NoSaaS-dev/human-owned-ai-ops` explaining the failure mode and proposed mitigation.
- For sensitive reports involving NoSaaS infrastructure or private assets, contact the maintainer privately through the official website contact channel on [https://nosaas.dev](https://nosaas.dev) rather than posting details in a public issue.
