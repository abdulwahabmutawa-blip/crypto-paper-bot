# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-31T05:54:24+00:00 · runs 8918 · equity **$445.30** (-55.47%) · cash $0.00 · open 10/10 · round trips 2947

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.27%/trade · realized $-554.38 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2520 | 49% | -0.28% | 46% | 46% | 8% |
| bottom | 427 | 47% | -0.27% | 40% | 41% | 19% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-31T03:01 | EIGENUSDT | surge | TARGET | 3.5 | +2.75% | $+1.08 |
| 2026-12-31T02:28 | EDENUSDT | bottom | TARGET | 3.2 | +2.75% | $+1.08 |
| 2026-12-31T01:23 | PORTALUSDT | surge | TARGET | 1.8 | +2.75% | $+1.08 |
| 2026-12-31T01:06 | POLUSDT | surge | TARGET | 1.8 | +2.75% | $+1.08 |
| 2026-12-31T00:50 | MSTRBUSDT | surge | TARGET | 1.2 | +2.75% | $+1.08 |
| 2026-12-31T00:33 | MUBARAKUSDT | surge | TARGET | 1.2 | +2.75% | $+1.08 |
| 2026-12-30T23:11 | WLFIUSDT | surge | STOP | 4.5 | -3.25% | $-1.28 |
| 2026-12-30T23:11 | DASHUSDT | surge | TARGET | 6.5 | +2.75% | $+1.14 |
| 2026-12-30T23:11 | UNIUSDT | surge | STOP | 2.0 | -3.25% | $-1.36 |
| 2026-12-30T23:11 | ARUSDT | surge | STOP | 3.5 | -3.25% | $-1.36 |
| 2026-12-30T23:11 | OPUSDT | surge | STOP | 5.0 | -3.25% | $-1.26 |
| 2026-12-30T23:11 | LINEAUSDT | surge | TARGET | 9.2 | +2.75% | $+1.14 |
| 2026-12-30T23:11 | TIAUSDT | surge | STOP | 11.8 | -3.25% | $-1.31 |
| 2026-12-30T23:11 | KORUBUSDT | bottom | STOP | 22.5 | -3.25% | $-1.18 |
| 2026-12-30T16:37 | MAVUSDT | surge | STOP | 0.5 | -3.25% | $-1.32 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-30T07:42 | GIGGLEUSDT | surge | 18.29 | 18.73 | +2.41% |
| 2026-12-30T23:11 | SNDKBUSDT | bottom | 85.59 | 86.16 | +0.67% |
| 2026-12-30T23:11 | NVDABUSDT | bottom | 136.25 | 136.86 | +0.45% |
| 2026-12-31T00:33 | BMNRBUSDT | surge | 13.15 | 13.36 | +1.60% |
| 2026-12-31T00:50 | PEPEUSDT | surge | 4.05e-06 | 3.97e-06 | -1.98% |
| 2026-12-31T01:06 | AVAXUSDT | surge | 5.786 | 5.756 | -0.52% |
| 2026-12-31T01:23 | PORTALUSDT | surge | 0.01626 | 0.01598 | -1.72% |
| 2026-12-31T02:28 | WLFIUSDT | surge | 0.0068 | 0.0067 | -1.47% |
| 2026-12-31T03:01 | MUBARAKUSDT | surge | 0.02792 | 0.02792 | +0.00% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
