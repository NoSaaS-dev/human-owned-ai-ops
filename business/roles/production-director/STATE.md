# Production Director State

> **[SYNTHETIC EXAMPLE — Northstar Relay Ltd. — max 80 lines]**
> Active delivery, capacity, and release state. Keep under 80 lines.

- **Last updated**: `2026-10-14`
- **Last session outcome**: Scoped technical companion repo & Marcus's 4.5-hour cap for the Single-VPS `$12/mo` deployment video (`examples/video-production.md`); paused Client #4 SLA clock pending DNS delegation.

## Weekly Non-Core Capacity Ledger (Week of 2026-10-12)

- **Tomas Lindqvist** (`28h` client delivery budget): `21h` committed (**1 of 2** active setup slots running; 1 slot paused on client DNS; `11` retainers steady at `~16h/wk` avg).
- **Marcus + Priya non-core cap** (`<= 20h/wk` combined ceiling): **`14.5h` booked** (`6h` retainer maintenance, `4h` installer automation, `4.5h` video demo environment verification) -> **`5.5h` buffer remaining**.

## Active Delivery & Release Commitments

| Workstream | Owner | Target Date | Hours Used / Cap | Status |
|---|---|---|---|---|
| **RelayForm `v1.8.0`** (DLQ batch replay `Issue #183` / `PR #184`) | Marcus & Priya | `2026-10-16` | Core budget | Preview green; awaiting human release tag |
| **Setup #4 — Kestrel Health** (`DEC-2026-002` pilot cohort) | Tomas | `2026-10-17` (paused) | `9.5h / 14.0h` | **Paused 48h** on client DNS (`0h` work while paused; `+4.5h` max completion authorized once DNS unblocks) |
| **Ubuntu 24.04 `<= 15m` installer smoke suite** (`KR2.2`) | Priya | `2026-10-23` | `6.0h / 12.0h` | In progress (`19m` current CI reading -> targeting `<= 15m`) |
| **Single-VPS `$12/mo` benchmark & video repo** (`DEC-2026-007`) | Marcus (tech) / Hannah | `2026-10-24` | `4.5h / 4.5h` (eng) | Demo script verified at `320 req/s` sustained |

## Active Risks & Operational Rules in Effect

1. **Enforce Prerequisite Gate strictly**: First `$4,500` `DEC-2026-003` setup (*FinLedger*, if closed this week) cannot book a cutover window until all 5 checklist items verify green (`17.5h` hard all-role cap).
2. **Resolve `PR #187` (`Issue #186`) manual escalation**: Marcus reserved `2.0h` Thursday morning to fix the reversible down-migration check on *zero-downtime signing secret rotation with dual-key window* (`2/2` automated retries reached).
3. **Handover tracking**: All roles log build/close hours and 14-day post-cutover Q&A hours separately on every setup.
