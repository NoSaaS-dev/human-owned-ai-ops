# Quarterly Objectives — Q4 2026

> **[SYNTHETIC EXAMPLE — Northstar Relay Ltd.]**
> Loaded at **Level 0** alongside [SNAPSHOT.md](SNAPSHOT.md) for all business sessions. Proposals that do not advance an active objective — or that violate an explicit non-goal — must be rejected or escalated as a strategic pivot.

- **Planning cycle**: `2026-10-01` to `2026-12-31` *(status baseline: `2026-10-14`)*
- **Owner**: Elena Vance (Founder & CEO)
- **Next formal review**: `2027-01-05`

---

## Objective 1: Scale Standardized Setup & Retainer Revenue Without Margin Erosion

Move monthly net cash flow from `+$2,600/mo` near-breakeven to `+$12,000/mo` sustainable profit while keeping delivery hours predictable.

| Key Result | Baseline (Q3 / Pilot Actuals) | Q4 Target | Verification Source |
|---|---|---|---|
| **KR1.1**: Close fixed-scope Production Setups at `$4,500` pricing (`DEC-2026-003`) | 4 pilot setups signed at `$3,500` (3 completed, 1 in cutover) | **6 new setups closed** at `$4,500` (`$27,000`) | Signed invoices |
| **KR1.2**: Maintain standalone direct gross margin at or above `60.0%` floor on every Q4 setup | **`44.9%` direct** (`39.1%` w/ template allocation; `19.0h` mean across `n = 3` completed `$3,500` setups) | **`>= 60.0%` per setup** (`<= 17.5h` hard cap / `16.0h` target across all roles; `17.73h` exact `60%` limit) | All-role delivery time logs + Finance Auditor check |
| **KR1.3**: Convert completed Setup clients into `$2,500/mo` Operational Retainers | 11 active retainers (`$27.5k` MRR) | **14 active retainers** (`$35.0k` MRR) | Active billing agreements |

## Objective 2: Harden RelayForm Core for Self-Hosted Production Teams

Eliminate the top operational reasons engineering teams hesitate to replace managed webhook SaaS tools.

| Key Result | Baseline (Q3 -> Oct 14 Status) | Q4 Target | Verification Source |
|---|---|---|---|
| **KR2.1**: Ship RelayForm `v1.8` with batch dead-letter queue (DLQ) replay & HMAC preservation | Manual CLI single-event retry (`PR #184` in preview `2026-10-14`) | **`v1.8.0` released** with header fidelity | GitHub release tag + integration suite |
| **KR2.2**: Reduce fresh single-VPS install time using automated installer validation | `~55 min` Q3 manual (`19 min` automated CI reading on `2026-10-14`, not yet at target) | **`<= 15 min`** verified on clean Ubuntu 24.04 | CI installer smoke test |
| **KR2.3**: Maintain zero P1 data-loss or signature-verification regressions | 0 P1 incidents in Q3 (0 QTD) | **0 P1 incidents** in Q4 | GitHub issue tracker |

## Objective 3: Build Repeatable Technical Inbound Pipeline

Increase qualified inbound discovery calls from `7/month` to `12/month` through practical engineering artifacts rather than paid PPC ad spend.

| Key Result | Baseline (Q3 -> Oct 14 Status) | Q4 Target | Verification Source |
|---|---|---|---|
| **KR3.1**: Publish step-by-step migration guides from commercial webhook SaaS tools | 1 published guide (`2` in progress under `DEC-2026-006`) | **4 complete guides** with working scripts | Docs repository & traffic logs |
| **KR3.2**: Ship reproducible technical walkthrough videos demonstrating real TCO savings | 0 published (`Video #1` companion repo in review under `DEC-2026-007`) | **2 videos published** with companion repos | Public video links + Git clones |
| **KR3.3**: Generate qualified ICP discovery calls attributable to technical content/pilots | `7 / month` trailing baseline | **`>= 12 / month`** by December | Discovery intake form ("How did you find us?") |

---

## Explicit Q4 Non-Goals (Do Not Propose or Fund)

1. **No hosted multi-tenant SaaS cloud offering**: We sell software clients truly own on their infrastructure, not a hosted webhook cloud that puts us on `24/7` pager duty.
2. **No custom hourly / Time-and-Materials consulting**: Every service offer must have a fixed price, fixed deliverable list, and explicit hour cap.
3. **No paid PPC / social ad experiments above `$500`**: Audience trust comes from reproducible benchmarks, migration scripts, and transparent TCO math.
4. **No hiring before `$48,000` sustained monthly revenue**: Solve delivery bottlenecks through installer automation and stricter client prerequisite gates first.
