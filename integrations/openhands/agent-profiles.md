# OpenHands Agent Profiles and Runtime Isolation

In OpenHands, **Agent Profiles** and **sandboxed conversations** provide the runtime primitives needed to enforce least-privilege access, role isolation, and model diversity without hardcoding provider logic into your Markdown files.

Official references: [OpenHands Agent Profiles Documentation](https://docs.openhands.dev/openhands/usage/agent-canvas/agent-profiles), [OpenHands Software Factory Guide](https://docs.openhands.dev/openhands/usage/use-cases/software-factory), and [Workspace Isolation Cookbook](https://docs.openhands.dev/cookbook/workspace-isolation).

---

## 1. Runtime Isolation Boundaries: What Is Enforced vs What Must Be Configured

Do **not** assume that "starting a new chat" isolates filesystems or credentials. Verify each boundary explicitly:

| Boundary | What It Isolates | Required Deployment Condition (Fail-Closed Check) |
|---|---|---|
| **Conversation session isolation** | Chat transcript, prompt history, and in-memory agent reasoning **only** | Always start a fresh conversation per Business Driver and **one fresh conversation per Independent Controller**. Note: two conversations pointed at the **same local host directory** still share uncommitted working-tree files — commit drafts to a Git branch first! |
| **Container filesystem isolation** | Checkout directory, temporary files, shell history, and running processes | Requires **Docker / Kubernetes sandboxed runtime mode** with per-run workspaces (never sandboxless host mode or `isolation="shared"` for multi-identity `02-developer` / `03-reviewer` runs). |
| **Per-profile secret scoping (`profile_secret_scope_v1`)** | Which saved secrets enter the container (`GITHUB_DEV_BOT_PAT` vs `GITHUB_REVIEW_BOT_PAT`) | Per [Agent Profiles docs](https://docs.openhands.dev/openhands/usage/agent-canvas/agent-profiles), existing profiles default to **`All secrets`**, and the secret scope picker (`All secrets` / **`None`** / **`Selected`**) appears **only when the connected Agent Server advertises `profile_secret_scope_v1`**. Verify `profile_secret_scope_v1` is active, set `ops-management` to **`None`** and each factory profile to **`Selected`** (with only its single token), and disable model switching and sub-agents on factory profiles. **If `profile_secret_scope_v1` or isolated Docker workspace mode is absent, halt privileged multi-identity runs (fail closed).** Production deploy keys must be absent from OpenHands entirely. |
| **Untrusted code vs review token separation** | Prevents malicious PR tests (`pytest`, `npm test`) from exfiltrating `GITHUB_REVIEW_BOT_PAT` | `factory-reviewer` inspects the diff and CI artifacts; **never** execute untrusted PR test scripts inside a container holding `GITHUB_REVIEW_BOT_PAT`. |
| **Prompt vs platform permissions** | `terminal` "read-only search" and `file_editor` "view only" are **prompt instructions**, not kernel barriers, if `terminal` bash is enabled | Enforce real boundaries via **omitted write tokens (`Selected` / `None`)**, **distinct GitHub bot accounts**, and **GitHub branch protection**, never prompt wording alone. |

---

## 2. Recommended Profile Topology

Configure four distinct profiles (with model switching and sub-agents disabled on the three factory profiles, following the [OpenHands Software Factory guide](https://docs.openhands.dev/openhands/usage/use-cases/software-factory)) rather than one shared profile left on `All secrets`:

| Profile Name | Used By | Recommended Model Class | Enabled Tools & Real Enforcement Boundary | `profile_secret_scope_v1` Mode & Secret |
|---|---|---|---|---|
| `ops-management` | On-demand Business Drivers & Controllers (`business/roles/*`) | Strong reasoning / synthesis model | `file_editor`, `terminal` (local private Git repo on feature branches) | **`None`** locally (or **`Selected`**: `["OPS_REPO_PAT"]` without push-to-main) |
| `factory-triage` | [01 — Triage](../../development/stations/01-triage.md) | Fast, cost-efficient reasoning model | `file_editor`, `terminal` (prompt-scoped to read-only inspection; **enforced by read-only repo token**), GitHub issue tools | **`Selected`**: `["GITHUB_TRIAGE_PAT"]` (`contents:read`, `issues:write`) |
| `factory-developer` | [02 — Developer](../../development/stations/02-developer.md) | Frontier coding model (Model Family A) | `terminal` (tests/build/git in isolated container), `file_editor` | **`Selected`**: `["GITHUB_DEV_BOT_PAT"]` (`contents:write` on non-protected branches, `pull_requests:write`) |
| `factory-reviewer` | [03 — Independent Reviewer](../../development/stations/03-reviewer.md) | Independent frontier model (Model Family B, if available) | `file_editor` (diff/code inspection — **do not run untrusted PR test binaries with PAT present**), GitHub review tools | **`Selected`**: `["GITHUB_REVIEW_BOT_PAT"]` (`contents:read`, `pull_requests:write` under a **distinct GitHub account**; note GitHub `pull_requests:write` permits PR reviews/comments/state edits while `contents:read` + branch protection block code push & merge to `main`) |

*(Note: [04 — Watchdog](../../development/stations/04-watchdog.md) runs as a deterministic Python script without an LLM conversation, so it requires no LLM profile — only a scoped GitHub status/PR token.)*

---

## 3. Enforcing Developer vs Reviewer Identity Separation

Native OpenHands profiles make [CONTRACT.md Section 1](../../development/CONTRACT.md#1-developer-reviewer-and-runtime-isolation) straightforward to enforce:

1. **Create two distinct GitHub user service accounts or two distinct GitHub Apps**:
   - `yourorg-dev-bot` -> store token in OpenHands Secrets as `GITHUB_DEV_BOT_PAT`
   - `yourorg-review-bot` -> store token in OpenHands Secrets as `GITHUB_REVIEW_BOT_PAT`
   - **Important**: Two installations of the *same* GitHub App share a single bot identity (`app-slug[bot]`) and **do not** satisfy GitHub's *"Require review from someone other than the last pusher"* rule. Always verify `dev_login != review_login`.
   *(See [OpenHands Cookbook: Service Account GitHub PAT](https://docs.openhands.dev/cookbook/service-account-github-pat).)*
2. **Bind each secret to its single profile**:
   - `factory-developer` allowlists `["GITHUB_DEV_BOT_PAT"]` only.
   - `factory-reviewer` allowlists `["GITHUB_REVIEW_BOT_PAT"]` only.
3. **Cross-family model pairing (configuration recommendation)**:
   Pairing two different model families across `factory-developer` and `factory-reviewer` reduces correlated blind spots on edge cases while keeping both stations bound to the exact same `development/CONTRACT.md`.

---

## 4. Illustrative Plugin-Spec Runtime Profile Declaration

On OpenHands Automations deployments supporting executable plugin specs (verify `/api/automation/v1/capabilities` on your server version; schema shown below is illustrative and not shipped as a package in this starter), declare explicit tool and secret allowlists so preflight validation fails closed on misconfigured profiles:

```json
{
  "name": "nosaas-independent-reviewer",
  "version": "0.1.0",
  "description": "Fresh-context PR reviewer bound to exact head SHA",
  "automation": {
    "schema_version": "openhands.automation.plugin.v1",
    "entrypoint": {
      "runner": "conversation",
      "command": "review-pr"
    },
    "runtime": {
      "agent_profile": {
        "required": true,
        "default_name": "factory-reviewer",
        "allowed_tools": ["terminal", "file_editor"],
        "allowed_mcp_server_refs": [],
        "allowed_secret_refs": ["GITHUB_REVIEW_BOT_PAT"]
      },
      "llm_profile": {
        "required": true,
        "default_name": "reviewer-llm"
      }
    }
  }
}
```

> **Boundary check**: Profile-level tool/secret scoping depends on your deployed OpenHands Automations capabilities (verify before enabling multi-bot runs). The rule requiring `Reviewed-SHA: <40-char-sha>` and AC traceability tables inside `commands/review-pr.md` is **custom NoSaaS engineering contract logic**.

---

## 5. Running On-Demand Business Roles in Agent Canvas

For business management (`business/`), avoid background automation altogether:

1. Open your **private operational repository** in **OpenHands Agent Canvas** using the `ops-management` profile.
2. OpenHands automatically loads root `AGENTS.md` (Level 0).
3. Start **Conversation 1** with the reusable prompt from `business/roles/strategist/CHARTER.md` (or `production-director` / `relations-director`). Commit the draft Decision Card + `STATE.md` closeout (`<= 15` changed lines) on branch `proposal/dec-YYYY-NNN` so the working tree is clean.
4. Click **New Conversation** for **Conversation 2** (`Finance Auditor`) and — for `Critical` or external-risk proposals — a separate **New Conversation** for **Conversation 3** (`Devil's Advocate`), each evaluating the **same committed branch SHA** independently.
5. Inspect the diff in the Agent Canvas **Files** diff tab, adjudicate any `CHALLENGE` or `VETO` in `## Human Decision`, update `business/decisions/README.md`, and merge locally.
