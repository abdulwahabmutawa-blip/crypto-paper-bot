# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-31T20:54:57+00:00 · runs 8972 · equity **$429.96** (-57.00%) · cash $0.00 · open 10/10 · round trips 2965

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-568.59 · worst day $-50.94 · trades/day 25.3

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2537 | 49% | -0.29% | 46% | 47% | 8% |
| bottom | 428 | 47% | -0.27% | 40% | 41% | 19% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-31T19:59 | TSTUSDT | surge | TARGET | 0.0 | +2.75% | $+1.04 |
| 2026-12-31T17:55 | SOXSBUSDT | surge | TARGET | 1.8 | +2.75% | $+1.03 |
| 2026-12-31T16:45 | KMNOUSDT | surge | STOP | 1.8 | -3.25% | $-1.24 |
| 2026-12-31T16:27 | ALGOUSDT | bottom | STOP | 1.2 | -3.25% | $-1.24 |
| 2026-12-31T16:27 | BMNRBUSDT | surge | STOP | 15.5 | -3.25% | $-1.32 |
| 2026-12-31T16:05 | COWUSDT | surge | STOP | 0.5 | -3.25% | $-1.24 |
| 2026-12-31T15:48 | SOLUSDT | surge | STOP | 0.8 | -3.25% | $-1.24 |
| 2026-12-31T15:32 | ZKUSDT | surge | STOP | 8.2 | -3.25% | $-1.27 |
| 2026-12-31T14:59 | ATOMUSDT | surge | STOP | 6.5 | -3.25% | $-1.27 |
| 2026-12-31T14:59 | SEIUSDT | surge | STOP | 7.0 | -3.25% | $-1.24 |
| 2026-12-31T14:59 | MUBARAKUSDT | surge | STOP | 11.8 | -3.25% | $-1.32 |
| 2026-12-31T14:59 | AVAXUSDT | surge | STOP | 13.8 | -3.25% | $-1.32 |
| 2026-12-31T11:07 | BANANAS31USDT | surge | STOP | 2.0 | -3.25% | $-1.31 |
| 2026-12-31T08:45 | PHAUSDT | surge | TARGET | 1.2 | +2.75% | $+1.08 |
| 2026-12-31T08:28 | WLFIUSDT | surge | STOP | 5.8 | -3.25% | $-1.32 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-30T23:11 | SNDKBUSDT | bottom | 85.59 | 83.14 | -2.86% |
| 2026-12-30T23:11 | NVDABUSDT | bottom | 136.25 | 134.69 | -1.14% |
| 2026-12-31T11:07 | WINUSDT | surge | 8.177e-05 | 8.283e-05 | +1.30% |
| 2026-12-31T16:27 | ANTBUSDT | bottom | 144.13 | 143.06 | -0.74% |
| 2026-12-31T17:55 | SOXSBUSDT | surge | 42.95 | 42.78 | -0.40% |
| 2026-12-31T19:42 | CHIPUSDT | surge | 0.02184 | 0.0217 | -0.64% |
| 2026-12-31T19:59 | SPCXBUSDT | surge | 151.62 | 152.17 | +0.36% |
| 2026-12-31T20:17 | TSLABUSDT | surge | 390.45 | 390.79 | +0.09% |
| 2026-12-31T20:17 | HYPEUSDT | surge | 70.72 | 70.95 | +0.33% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
