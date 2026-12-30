# Devil's Advocate State

> **[SYNTHETIC EXAMPLE — Northstar Relay Ltd. — max 80 lines]**
> Active risk watchpoints, recent pre-mortem verdicts, and validated failure patterns. Keep under 80 lines.

- **Last updated**: `2026-10-14`
- **Last session outcome**: Issued `CHALLENGE` on Draft v1 of `Critical` card `DEC-2026-005` (*Technical Webhook Evidence Readiness Assessment*, `$4,000`, 3 clients) — requiring renaming from *"SOC 2 Audit"*, explicit non-CPA attestation SOW clause, and 1-assessment/week concurrency cap (revised v2 now awaiting Elena's human decision).

## Recent Pre-Mortem Verdicts

| Artifact | Verdict (`2026-10-14`) | Primary Risk Surfaced & Guardrail Applied |
|---|---|---|
| `DEC-2026-003` (`$4,500` Setup v2, `Critical`) | `PASS` | Buyer friction still `< $5k` corporate card threshold; 14-day / `6.0h` handover cutoff closes the open-ended Slack drain observed in `DEC-2026-002`. |
| `DEC-2026-005` (`$4,000` Evidence Assessment, `Critical`) | `CHALLENGE` (v2 awaiting Elena) | Risk of buyers mistaking technical webhook review for CPA SOC 2 attestation; mitigated in v2 by renaming to *"Technical Webhook Evidence Readiness Assessment"* + SOW disclaimer + 1/wk cap. |
| `DEC-2026-006` (*"Own Your Webhook Queue"* Campaign) | `CHALLENGE` -> Resolved (`Accepted`) | Draft comparison table cited competitor enterprise pricing without public URL; replaced on `2026-10-07` with verifiable public overage math + dated citation prior to `2026-10-08` approval. |
| `DEC-2026-007` (Video #1 `$12/mo` Single-VPS Deploy) | `PASS` (`Accepted`) | Explicitly states `300 req/s` single-node ceiling and lack of automatic DB failover so regulated buyers do not misdeploy single-node setups in production. |

## Active Organizational Risk Watchlist (Q4 2026)

1. **Founder discovery bandwidth squeeze**: Moving from `7` to `12` discovery calls/month (`O3`) while Elena also handles sales closes + `DEC-2026-005` diagnostics risks bottlenecking Elena's `15h/wk` sales block. Watch qualification filter closely in November.
2. **Client IT stall contagion**: Client #4 (*Kestrel Health*) DNS stall confirms our `DEC-2026-002` pre-mortem — without enforcing the 10-day pause clause, paused projects pile up simultaneously when client IT unblocks all at once.
3. **Compliance-adjacent language creep**: As more healthcare/fintech leads arrive, watch every landing page edit for accidental *"HIPAA/SOC 2 compliant out of the box"* phrasing (`comms/README.md` automatic `VETO` rule).
