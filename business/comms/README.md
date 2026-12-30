# Communications and Positioning Guidelines

> **[SYNTHETIC EXAMPLE — Northstar Relay Ltd.]**
> Level 1 domain reference loaded by [Relations Director](../roles/relations-director/CHARTER.md), [Strategist](../roles/strategist/CHARTER.md), and [Devil's Advocate](../roles/devils-advocate/CHARTER.md) for external messaging, content briefs, launch posts, and video scripts.

---

## 1. Core Positioning

- **One-line pitch**: *RelayForm is an MIT-licensed webhook ingestion and dead-letter routing engine you deploy on your own servers in under 30 minutes — predictable infrastructure cost, full data residency, zero per-event SaaS tax.* *(Note: Do not advertise "15-minute install" externally until `OBJECTIVES.md` `KR2.2` lowers our verified Ubuntu CI installer smoke test from `19 min` to `<= 15 min`.)*
- **Primary audience**: Staff/Senior Platform Engineers, VPs of Engineering, and technical founders managing `5M–200M` webhook events/month who are tired of `$2,000+/mo` usage bills or third-party payload inspection risks.
- **Commercial bridge**: Anyone can self-host RelayForm free forever. Teams that want hardened HA Terraform setups, migration cutover without downtime, or ongoing security maintenance buy our fixed-scope **Production Setup (`$4,500`)** or **Operational Retainer (`$2,500/mo`)**.

---

## 2. Editorial Voice and Proof Standards

1. **Show runnable proof, not adjectives**: Every technical article, migration guide, or video must include reproducible commands, configuration files, or honest TCO math with stated workload assumptions.
2. **State failure modes upfront**: Clearly document when a single `$12/mo` VPS is sufficient (for example, `<= 300 req/sec` sustained with async local queue) and when a team needs multi-node failover or managed RDS. Honesty about limits earns senior engineer trust faster than hype.
3. **Respect competitors**: Compare architectural models (per-event SaaS proxy vs owned VPC instance) factually. Never publish outdated competitor pricing or unverified throughput claims.
4. **No dark patterns**: No gated PDFs requiring work emails to read technical documentation, no fake scarcity ("only 2 spots left!"), and no fabricated testimonials.

---

## 3. Forbidden Claims (Automatic VETO Triggers)

Any external asset containing the following must be blocked before publication:

- **"SOC 2 Certified" / "HIPAA Certified"**: Software itself is not certified; state accurately that *RelayForm runs entirely inside the customer's own SOC 2 / HIPAA VPC boundary with zero external telemetry*.
- **"Zero-maintenance" or "100% uptime guaranteed"**: Self-hosted software still requires OS patching, disk monitoring, and backup verification.
- **Unverified benchmark or setup-time numbers**: Never cite RPS, latency percentiles, setup times, or cost savings that outrun verified CI smoke tests (`19 min` current Ubuntu install time as of `2026-10-14`) or lack a committed benchmark script and hardware specification in our public repository.
- **Client names or logos without written permission**: Use anonymized architectural profiles (*"a 40-engineer EU fintech"*) unless written logo sign-off is recorded.

---

## 4. Channels and Attribution

| Channel | Cadence & Purpose | Primary Call to Action (CTA) |
|---|---|---|
| **Technical Docs & Migration Guides** | 1–2 deep guides/month targeting high-intent migration searches | Run the open-source migration script OR book a 30-min Production Setup scoping call |
| **Educational Video Walkthroughs** | 1 reproducible 10–15 min build video/month | Clone companion GitHub repo + link fixed-scope Production Setup page |
| **Engineering Newsletter** (`1,850` subs) | Bi-weekly release notes, post-mortems, and architecture essays | Direct reply to founder / technical asset link |
| **GitHub Discussions & Issues** | Daily community support (time-boxed to `<= 1h/day`) | Self-serve docs; flag commercial setup inquiries for Tomas/Elena |

Every campaign or content asset above `Routine` effort (`> 8 hours` or `> $500` spend) requires a brief or Decision Card defining its target measurable signal (qualified discovery calls, companion repo clones, or completed migration script runs — never vanity impressions alone).
