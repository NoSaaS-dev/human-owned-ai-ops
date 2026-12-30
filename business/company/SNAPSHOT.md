# Company Snapshot — Northstar Relay

> **[SYNTHETIC EXAMPLE — max 120 lines]**
> Fictional baseline used across all starter templates. Replace every section below in your **private** operational copy before running real business decisions.

- **Last updated**: `2026-10-14` *(canonical baseline snapshot across starter files)*
- **Decision owner**: Elena Vance (Founder & CEO)
- **Entity & model**: Self-funded B2B open-source software + productized implementation studio (remote, US/EU)

## 1. What We Sell

1. **RelayForm Core (MIT Open Source — `$0`)**
   Self-hostable webhook ingestion, schema validation, dead-letter queuing, and form-routing engine for technical teams replacing usage-taxed webhook SaaS tools.
2. **Self-Hosted Production Setup (`$4,500` fixed fee; upgraded `2026-10-14` from `$3,500` pilot per `DEC-2026-003`)**
   Turnkey deployment on the client's cloud/VPS (Terraform/Docker, TLS, PostgreSQL HA backups, Prometheus alerts, and a capped 14-day / 6-hour handover window; `17.5h` hard internal all-role labor cap).
3. **Operational Maintenance Retainer (`$2,500 / month`, annual or quarterly)**
   Monthly upgrades, security patching, custom routing rule reviews, and next-business-day SLA (currently **11 active clients** = `$27,500` contracted MRR).

## 2. Team & Weekly Capacity Constraints

Total headcount: **5 FTE + 1 part-time contractor** (`175` productive FTE hours/week — `35h/wk` per FTE after meetings/admin):

| Person | Role | Weekly Capacity Split | Hard Constraint |
|---|---|---|---|
| **Elena Vance** | Founder & CEO | 15h sales/discovery, 10h strategy/ops, 10h product | Final sign-off on all `Material`/`Critical` cards |
| **Marcus Chen** | Lead Systems Engineer | 24h core OSS engine, 11h client escalations/reviews | Max **8h/wk** on client delivery or content |
| **Priya Nair** | Full-Stack Engineer | 22h core product & installers, 13h retainer/setups | No weekend cutovers |
| **Tomas Lindqvist** | Delivery & Client Ops Lead | 28h client setups & retainers, 7h runbook automation | Max **2 concurrent** Production Setups |
| **Hannah Brooks** | Dev Content & Partnerships | 30h technical guides, docs, videos, campaigns, 5h community | Zero paid ad management experience |
| *External Bookkeeper* | Accounting (part-time) | 8h/month monthly close & invoice reconciliation | Does not model unit economics |

## 3. Financial Reality & Guardrails

- **Operating cash reserve**: `$194,000` (zero debt, zero outside venture capital)
- **Gross monthly operating expense**: `$38,200 / month` (`$35,800` payroll/contractors + `$1,650` ops/legal/software + `$750` infra/AI cap -> `5.08 months` zero-revenue gross reserve)
- **Trailing 90-day average monthly revenue**: `$40,800 / month` (`$27,500` retainer MRR + `$13,300` setup fees -> `+$2,600 / month` current net cash flow)
- **Cash reserve & stress-runway floor**: **`$153,000` hard reserve floor** (`9.00 months` vs **`11.41 months`** current under our `$17,000/mo` stress-burn model: `$38,200` gross burn minus `$21,200` post-23%-churn retainer MRR, assuming `$0` new setup sales; `4.01 months` zero-revenue gross floor)
- **Direct gross margin floor**: **`>= 60.0%`** standalone on every commercial service or retainer at `$100/hr` all-role delivery cost (`1.5%` blended payment fee; no cross-deal blended subsidies)
- **Aggregate single-decision caps before `Critical` escalation**:
  - Direct cash outlay `<= $3,000.00` (recurring `<= $500.00/mo`) and **aggregate program/pilot hours `<= 25.0 hours`**
  - Infrastructure + AI model spend cap: **`$750 / month`** (`$200` servers/CI, `<= $550` LLM APIs)

## 4. Ideal Customer Profile (ICP) & Anti-ICP

- **ICP**: Series A–C SaaS, fintech, and digital health engineering teams (`15–120` engineers) spending `$1,500–$8,000/mo` on SaaS webhook/event relays or facing data-residency requirements (HIPAA / EU sovereign hosting).
- **Buyer**: VP of Engineering, Staff Platform Engineer, or CTO with discretionary authority up to `$10,000`.
- **Anti-ICP (Do Not Pursue)**:
  - Non-technical agencies wanting custom frontend form builders.
  - Enterprise procurement deals requiring custom SLA redlines, 90-day net terms, or bespoke on-call (`24/7` pager).
  - Hourly staff-augmentation engagements (`Time & Materials` coding).

## 5. Active Traction & Operational Bottlenecks

- **Open-source adoption**: `4,200` GitHub stars, `~310` known production Docker deployments, `1,850` newsletter subscribers.
- **Sales conversion**: Inbound discovery calls convert at `38%` to Production Setups; `55%` of Setup clients convert to `$2,500/mo` Retainers within 60 days.
- **Current bottleneck #1**: Qualified top-of-funnel discovery calls (`7/month` current vs `12/month` needed to keep Tomas at healthy utilization without founder outbound grind).
- **Current bottleneck #2**: Client-side prerequisites (DNS delegation, VPC firewall rules, SSO metadata) stall Setup timelines unless gated upfront.

## 6. Standing Operating Rules

1. Core `RelayForm` engine stays 100% MIT open source — no "open-core" crippled auth gates.
2. Every client engagement must be fixed-scope with a written prerequisite checklist and handover cutoff.
3. Never commit Marcus + Priya beyond **20 combined hours/week** outside core product and automation maintenance.
