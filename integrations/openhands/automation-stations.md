# OpenHands Automation Stations Mapping

This guide maps the four reference stations in [../../development/stations/](../../development/stations/) onto **OpenHands Automations** ([Official Docs](https://docs.openhands.dev/openhands/usage/automations/overview)).

---

## 1. Choosing Webhook Events vs Cron Polling

OpenHands Automations natively support two trigger modes: **Event triggers** (signed inbound webhooks) and **Cron triggers** (scheduled execution). Pick based on network reachability:

| Deployment Topology | Recommended Trigger Mode | Why |
|---|---|---|
| **Local workstation or private VPN / RFC-1918 server** (`RUNTIME_URL` local or unset) | **Cron Polling** (`*/15 * * * *` for Triage/Dev/Review; `*/5 * * * *` for Watchdog) | GitHub cannot deliver inbound webhooks to a private IP without exposing an ingress tunnel. Outbound HTTPS polling works securely behind NAT/firewalls. |
| **Publicly reachable HTTPS self-hosted server or OpenHands Cloud** | **Event Triggers** for Triage/Dev/Review + **5-min Cron Reconciliation** for Watchdog | Near-instant station startup on `issues.opened`, `issues.labeled`, and `pull_request.synchronize`, while Watchdog cron catches delayed check suites or missed deliveries. |

---

## 2. Station-by-Station Runner Selection

A critical cost and reliability rule in OpenHands Automations: **use LLM conversation runners only where judgment is required, and use a deterministic `script` runner where boolean state rules suffice.**

| Station | Recommended OpenHands Runner | Trigger & Provenance Filter | State & Idempotency Mechanism |
|---|---|---|---|
| **01 — Triage** | `conversation` runner with `factory-triage` profile | Event: `issues.opened` / `issues.labeled`<br/>*or* Cron: `*/15 * * * *` | Skips issues already carrying `triage-proposed-ready`, `ready-for-dev`, `needs-clarification`, or `human-only`; applies `triage-proposed-ready` (never `ready-for-dev`) |
| **02 — Developer** | `conversation` runner with `factory-developer` profile | Event: `issues.labeled` (`ready-for-dev` applied by **human with API-verified repo `admin`/`maintain`/`write` permission**) or Watchdog retry dispatch | Verifies container/secret isolation, human label actor's repository write/maintain/admin permission, and atomic CAS claim lease `(repo, issue_id)` before starting |
| **03 — Reviewer** | `conversation` runner with `factory-reviewer` profile (no untrusted test execution with PAT) | Event: `["pull_request.opened", "pull_request.ready_for_review", "pull_request.synchronize"]` restricted to **same-repo PRs authored by `DEVELOPER_BOT_LOGIN`** | Queries GitHub reviews on startup; exits immediately if `REVIEWER_BOT_LOGIN` already reviewed `pr.head.sha` |
| **04 — Watchdog** | **`script` runner (pure Python, NO LLM)** | Cron: `*/5 * * * *` | Uses atomic CAS state record (`retry_count`, `dispatched_sha`, `dispatch_run_id`, `dispatched_at`, `promoted_head_sha`, `promoted_base_sha`, `promoted_tested_sha`, `preview_sha`, `pending_op`, `pending_key`, `lease_expires_at`) per `(repo, pr_number)` |

*(Note: OpenHands officially documents a four-automation **[Software Factory](https://docs.openhands.dev/openhands/usage/use-cases/software-factory)** (`triage`, `developer`, `reviewer`, and `watchdog`) with `Selected` per-profile secrets and current-revision checks, as well as [Prebuilt Automations](https://docs.openhands.dev/openhands/usage/agent-canvas/prebuilt-automations). This guide layers **NoSaaS-specific delivery constraints** on top of those official OpenHands primitives — specifically stopping Watchdog at `preview-ready` for human product acceptance & release rather than auto-merging to production, enforcing per-suite non-zero test manifests and human approval on `.github/workflows/`, and keeping this folder strictly an integration guide without shipping runnable station tarballs.)*

---

## 3. Illustrative Event-Triggered Reviewer Registration

On a deployment with a built-in `github` event source enabled ([Event Automations Docs](https://docs.openhands.dev/openhands/usage/automations/event-automations)), an event filter narrows runs strictly to non-draft factory pull requests in a target repository:

```json
{
  "name": "RelayForm 03 Independent Reviewer",
  "plugin": {
    "source": "github:northstar-relay/factory-plugins",
    "repo_path": "plugins/reviewer",
    "ref": "v0.1.0"
  },
  "config": {
    "repository": "northstar-relay/relayform",
    "contract_path": "development/CONTRACT.md"
  },
  "trigger": {
    "type": "event",
    "source": "github",
    "on": [
      "pull_request.opened",
      "pull_request.ready_for_review",
      "pull_request.synchronize"
    ],
    "filter": "repository.full_name == 'northstar-relay/relayform' && !pull_request.draft && pull_request.head.repo.full_name == 'northstar-relay/relayform' && pull_request.user.login == 'ns-dev-bot' && starts_with(pull_request.head.ref, 'factory/issue-')"
  },
  "timeout": 900
}
```

---

## 4. Illustrative No-LLM Watchdog Skeleton (`script` Runner Pattern)

At `*/5 * * * *` (288 runs/day), running Watchdog as an LLM prompt would burn ~8,600 LLM sessions per month on pure JSON comparison. Packaging Watchdog as a deterministic Python script executes at **$0.00 LLM token cost**.

> **Reference skeleton note**: The snippet below is a **non-executable integration skeleton** showing how deployment-injected callback variables (`AUTOMATION_CALLBACK_URL`, `AUTOMATION_RUN_ID`, `AUTOMATION_CALLBACK_API_KEY` — verify against your OpenHands Automations version) wrap the 12-step transition table in [../../development/stations/04-watchdog.md](../../development/stations/04-watchdog.md).

```python
"""Illustrative non-executable Watchdog skeleton (stdlib Python, zero LLM calls).
Implement `reconcile_open_factory_prs()` using the 12-step state table in 04-watchdog.md.
"""
import json
import os
import sys
import urllib.request


def fire_callback(status="COMPLETED", error=None, conversation_id=None):
    """Deployment-specific OpenHands automation completion callback."""
    url = os.environ.get("AUTOMATION_CALLBACK_URL", "")
    if not url:
        return
    payload = {"status": status, "run_id": os.environ.get("AUTOMATION_RUN_ID", "")}
    if error:
        payload["error"] = error
    if conversation_id:
        payload["conversation_id"] = conversation_id
    req = urllib.request.Request(
        url,
        data=json.dumps(payload).encode("utf-8"),
        headers={
            "Content-Type": "application/json",
            "Authorization": f"Bearer {os.environ.get('AUTOMATION_CALLBACK_API_KEY', '')}",
        },
    )
    urllib.request.urlopen(req, timeout=10)


def reconcile_open_factory_prs():
    """Follow exact 12-step evaluation order in development/stations/04-watchdog.md Section 6:
    1-2. Halt ('needs-human') on untrusted repo/author; skip draft or 'needs-human' PRs.
    3. Reconcile expired pending_op by idempotency key once, or fail closed ('ESCALATE_AMBIGUOUS_SIDE_EFFECT').
    4-5. Escalate unapproved '.github/workflows/' edits; revoke readiness & block on human CHANGES_REQUESTED.
    6. Verify CI (head + base + tested_commit_sha + non-zero tests), bot review & deployed preview binding;
       revoke stale 'preview-ready' immediately on head/base move, red CI, or broken binding.
    7-10. Escalate dirty/blocked/behind mergeability (0 retries); dispatch bounded retries ONLY on explicit
       CI failure or bot CHANGES_REQUESTED (with MAX_REMEDIATION_SECONDS & stalled-runner check).
    11-12. Only after full readiness passes: reconcile missing label, return NOOP_ALREADY_PROMOTED, or promote once.
    """
    raise NotImplementedError("Wire to your GitHub repository API, CAS store, and preview hook")


if __name__ == "__main__":
    # Fail closed: an unimplemented stub MUST report FAILED and exit non-zero, never COMPLETED.
    try:
        reconcile_open_factory_prs()
        fire_callback("COMPLETED")
    except Exception as exc:
        print(f"Watchdog halted (fail-closed): {exc}", file=sys.stderr)
        fire_callback("FAILED", error=str(exc))
        sys.exit(1)
```

---

## 5. Security Checklist for OpenHands Automation Deployments

1. **Treat issue and PR text as untrusted input**: External and internal issue bodies can contain untrusted or prompt-injected instructions. Never trigger initial `02-developer` execution from issue authorship, organization `MEMBER` status alone, or a `01-triage` bot label (`triage-proposed-ready`) — always verify via the GitHub API that `ready-for-dev` was applied by a human maintainer holding `admin`, `maintain`, or `write` permission on the target repository.
2. **Keep production deploy credentials out of OpenHands**: Store preview/staging hooks separately from production deployment keys. Human production releases run outside agent sandboxes after human acceptance.
3. **Set explicit run timeouts**: Bound `timeout` (for example, `600s` for Triage, `1800s` for Developer, `900s` for Reviewer) so hung test processes cannot hold sandboxes indefinitely.
