# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-11-29T21:08:12+00:00 · runs 7029 · equity **$493.34** (-50.67%) · cash $-0.00 · open 10/10 · round trips 2296

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.31%/trade · realized $-506.50 · worst day $-50.94 · trades/day 26.7

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 1968 | 48% | -0.29% | 46% | 47% | 7% |
| bottom | 328 | 44% | -0.41% | 39% | 43% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-11-29T20:00 | SOXLBUSDT | surge | TARGET | 6.2 | +2.75% | $+1.23 |
| 2026-11-29T19:09 | KORUBUSDT | surge | TARGET | 2.0 | +2.75% | $+1.23 |
| 2026-11-29T14:58 | GRAMUSDT | bottom | TARGET | 6.0 | +2.75% | $+1.19 |
| 2026-11-29T14:58 | SKHYBUSDT | surge | TARGET | 10.2 | +2.75% | $+1.21 |
| 2026-11-29T14:41 | WIFUSDT | bottom | TARGET | 6.2 | +2.75% | $+1.24 |
| 2026-11-29T13:34 | MEGAUSDT | surge | TARGET | 2.2 | +2.75% | $+1.17 |
| 2026-11-29T13:34 | ONDOUSDT | bottom | TARGET | 4.8 | +2.75% | $+1.19 |
| 2026-11-29T13:34 | KORUBUSDT | surge | TARGET | 6.2 | +2.75% | $+1.22 |
| 2026-11-29T13:00 | SOXLBUSDT | surge | TARGET | 8.5 | +2.75% | $+1.21 |
| 2026-11-29T11:01 | BCHUSDT | surge | STOP | 15.5 | -3.25% | $-1.43 |
| 2026-11-29T08:44 | PEPEUSDT | bottom | STOP | 17.5 | -3.25% | $-1.43 |
| 2026-11-29T08:44 | HBARUSDT | bottom | STOP | 17.8 | -3.25% | $-1.48 |
| 2026-11-29T08:13 | NIGHTUSDT | surge | TARGET | 2.8 | +2.75% | $+1.21 |
| 2026-11-29T07:42 | DODOUSDT | surge | STOP | 16.8 | -3.25% | $-1.48 |
| 2026-11-29T07:11 | ESPUSDT | surge | STOP | 0.5 | -3.25% | $-1.49 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-11-29T06:09 | LINKUSDT | surge | 9.287 | 9.191 | -1.03% |
| 2026-11-29T07:42 | NVDABUSDT | surge | 150.32 | 151.05 | +0.49% |
| 2026-11-29T13:00 | MUBUSDT | surge | 658.68 | 666.03 | +1.12% |
| 2026-11-29T13:34 | EWYBUSDT | surge | 139.27 | 140.09 | +0.59% |
| 2026-11-29T13:34 | SNDKBUSDT | surge | 89.4 | 89.07 | -0.37% |
| 2026-11-29T14:41 | NBISBUSDT | surge | 91.37 | 91.93 | +0.61% |
| 2026-11-29T14:58 | QQQBUSDT | surge | 656.42 | 655.69 | -0.11% |
| 2026-11-29T19:09 | MUBARAKUSDT | surge | 0.02324 | 0.02309 | -0.65% |
| 2026-11-29T20:00 | MARSCOINUSDT | surge | 0.0315 | 0.0312 | -0.95% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
