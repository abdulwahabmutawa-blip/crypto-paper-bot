# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-22T04:13:43+00:00 · runs 8173 · equity **$450.72** (-54.93%) · cash $79.45 · open 8/10 · round trips 2697

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.30%/trade · realized $-549.20 · worst day $-50.94 · trades/day 25.0

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2301 | 48% | -0.30% | 46% | 47% | 8% |
| bottom | 396 | 46% | -0.31% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-22T03:55 | EWYBUSDT | surge | TIME | 24.0 | -1.26% | $-0.49 |
| 2026-12-22T03:05 | MINIMAXBUSDT | surge | STOP | 0.0 | -3.25% | $-1.31 |
| 2026-12-22T02:31 | GOOGLBUSDT | surge | TIME | 24.0 | +0.62% | $+0.24 |
| 2026-12-21T15:50 | MINIMAXBUSDT | surge | STOP | 8.2 | -3.25% | $-1.46 |
| 2026-12-21T15:16 | KORUBUSDT | surge | STOP | 7.2 | -3.25% | $-1.34 |
| 2026-12-21T15:00 | TAOUSDT | bottom | STOP | 22.8 | -3.25% | $-1.36 |
| 2026-12-21T14:43 | MUBUSDT | surge | STOP | 7.5 | -3.25% | $-1.31 |
| 2026-12-21T09:55 | NBISBUSDT | surge | TARGET | 6.5 | +2.75% | $+1.05 |
| 2026-12-21T09:04 | NIGHTUSDT | surge | STOP | 15.2 | -3.25% | $-1.41 |
| 2026-12-21T07:57 | ETCUSDT | surge | STOP | 17.2 | -3.25% | $-1.39 |
| 2026-12-21T07:23 | ZKUSDT | surge | TARGET | 0.2 | +2.75% | $+1.20 |
| 2026-12-21T07:06 | LTCUSDT | surge | STOP | 15.0 | -3.25% | $-1.36 |
| 2026-12-21T06:49 | ALLOUSDT | surge | TARGET | 14.5 | +2.75% | $+1.16 |
| 2026-12-21T06:49 | NVDABUSDT | bottom | TARGET | 16.2 | +2.75% | $+1.17 |
| 2026-12-21T03:30 | TRXUSDT | bottom | TIME | 24.0 | -0.89% | $-0.35 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-21T06:49 | ORCLBUSDT | surge | 124.1 | 120.1 | -3.22% |
| 2026-12-22T00:51 | ZKUSDT | bottom | 0.00587 | 0.00593 | +1.02% |
| 2026-12-22T00:51 | TRXUSDT | bottom | 0.2771 | 0.2785 | +0.51% |
| 2026-12-22T00:51 | NBISBUSDT | bottom | 99.43 | 98.21 | -1.23% |
| 2026-12-22T03:21 | BCHUSDT | surge | 183.5 | 182 | -0.82% |
| 2026-12-22T04:12 | BMTUSDT | surge | 0.01431 | 0.01485 | +3.77% |
| 2026-12-22T04:12 | GTCUSDT | surge | 0.09794 | 0.09802 | +0.08% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
