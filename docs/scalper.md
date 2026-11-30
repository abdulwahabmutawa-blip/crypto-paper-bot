# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-11-30T00:43:50+00:00 · runs 7042 · equity **$489.85** (-51.02%) · cash $87.23 · open 8/10 · round trips 2302

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.31%/trade · realized $-512.64 · worst day $-50.94 · trades/day 26.5

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 1972 | 48% | -0.30% | 46% | 47% | 7% |
| bottom | 330 | 44% | -0.41% | 39% | 43% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-11-29T13:34 | MEGAUSDT | surge | TARGET | 2.2 | +2.75% | $+1.17 |
| 2026-11-29T13:34 | ONDOUSDT | bottom | TARGET | 4.8 | +2.75% | $+1.19 |
| 2026-11-29T13:34 | KORUBUSDT | surge | TARGET | 6.2 | +2.75% | $+1.22 |
| 2026-11-29T13:00 | SOXLBUSDT | surge | TARGET | 8.5 | +2.75% | $+1.21 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-11-29T07:42 | NVDABUSDT | surge | 150.32 | 151.7 | +0.92% |
| 2026-11-29T13:00 | MUBUSDT | surge | 658.68 | 670.15 | +1.74% |
| 2026-11-29T13:34 | EWYBUSDT | surge | 139.27 | 139.86 | +0.42% |
| 2026-11-29T13:34 | SNDKBUSDT | surge | 89.4 | 89.37 | -0.03% |
| 2026-11-29T14:41 | NBISBUSDT | surge | 91.37 | 92.05 | +0.74% |
| 2026-11-29T14:58 | QQQBUSDT | surge | 656.42 | 657 | +0.09% |
| 2026-11-29T23:02 | LDOUSDT | bottom | 0.2293 | 0.2331 | +1.66% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
