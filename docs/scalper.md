# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-11-30T03:54:15+00:00 · runs 7052 · equity **$492.30** (-50.77%) · cash $0.00 · open 10/10 · round trips 2306

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.31%/trade · realized $-510.40 · worst day $-50.94 · trades/day 26.5

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 1975 | 48% | -0.30% | 46% | 47% | 7% |
| bottom | 331 | 44% | -0.40% | 39% | 43% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-11-30T03:37 | HYPEUSDT | surge | TARGET | 1.8 | +2.75% | $+1.22 |
| 2026-11-30T03:21 | LDOUSDT | bottom | TARGET | 4.0 | +2.75% | $+1.22 |
| 2026-11-30T01:46 | SNXXBUSDT | surge | STOP | 0.0 | -3.25% | $-1.45 |
| 2026-11-30T01:30 | MUBUSDT | surge | TARGET | 12.0 | +2.75% | $+1.24 |
| 2026-11-30T00:42 | THEUSDT | bottom | STOP | 1.0 | -3.25% | $-1.42 |
| 2026-11-30T00:42 | SENTUSDT | bottom | TARGET | 1.0 | +2.75% | $+1.20 |
| 2026-11-29T23:19 | AVAUSDT | surge | STOP | 1.2 | -3.25% | $-1.44 |
| 2026-11-29T23:19 | MUBARAKUSDT | surge | STOP | 4.0 | -3.25% | $-1.50 |
| 2026-11-29T23:02 | LINKUSDT | surge | STOP | 16.8 | -3.25% | $-1.49 |
| 2026-11-29T21:56 | MARSCOINUSDT | surge | STOP | 1.5 | -3.25% | $-1.49 |
| 2026-11-29T20:00 | SOXLBUSDT | surge | TARGET | 6.2 | +2.75% | $+1.23 |
| 2026-11-29T19:09 | KORUBUSDT | surge | TARGET | 2.0 | +2.75% | $+1.23 |
| 2026-11-29T14:58 | GRAMUSDT | bottom | TARGET | 6.0 | +2.75% | $+1.19 |
| 2026-11-29T14:58 | SKHYBUSDT | surge | TARGET | 10.2 | +2.75% | $+1.21 |
| 2026-11-29T14:41 | WIFUSDT | bottom | TARGET | 6.2 | +2.75% | $+1.24 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-11-29T07:42 | NVDABUSDT | surge | 150.32 | 150.46 | +0.09% |
| 2026-11-29T13:34 | EWYBUSDT | surge | 139.27 | 141.66 | +1.72% |
| 2026-11-29T13:34 | SNDKBUSDT | surge | 89.4 | 90.19 | +0.88% |
| 2026-11-29T14:41 | NBISBUSDT | surge | 91.37 | 92.11 | +0.81% |
| 2026-11-29T14:58 | QQQBUSDT | surge | 656.42 | 657.08 | +0.10% |
| 2026-11-30T01:30 | MUBUSDT | surge | 670.94 | 676.38 | +0.81% |
| 2026-11-30T01:46 | ZAMAUSDT | surge | 0.05399 | 0.05468 | +1.28% |
| 2026-11-30T03:21 | SKHYBUSDT | surge | 124.54 | 124.61 | +0.06% |
| 2026-11-30T03:37 | ANTBUSDT | surge | 94.07 | 94.36 | +0.31% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
