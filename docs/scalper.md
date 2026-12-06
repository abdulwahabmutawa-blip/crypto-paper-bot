# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-06T02:55:44+00:00 · runs 7292 · equity **$494.67** (-50.53%) · cash $0.00 · open 10/10 · round trips 2369

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.30%/trade · realized $-507.54 · worst day $-50.94 · trades/day 26.0

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2028 | 49% | -0.29% | 46% | 47% | 7% |
| bottom | 341 | 45% | -0.38% | 40% | 43% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-04T18:04 | HBARUSDT | bottom | STOP | 4.0 | -3.25% | $-1.49 |
| 2026-12-04T17:13 | SUSDT | surge | STOP | 3.8 | -3.25% | $-1.48 |
| 2026-12-04T17:13 | FFUSDT | surge | STOP | 2.0 | -3.25% | $-1.48 |
| 2026-12-04T17:13 | SPCXBUSDT | bottom | STOP | 3.2 | -3.25% | $-1.47 |
| 2026-12-04T13:54 | SOXLBUSDT | bottom | TARGET | 1.5 | +2.75% | $+1.24 |
| 2026-12-04T13:54 | QNTUSDT | bottom | TARGET | 1.5 | +2.75% | $+1.24 |
| 2026-12-04T12:44 | SUSDT | surge | TARGET | 0.2 | +2.75% | $+1.24 |
| 2026-12-04T12:44 | MEGAUSDT | surge | TARGET | 0.2 | +2.75% | $+1.24 |
| 2026-12-03T13:17 | YBUSDT | surge | STOP | 1.8 | -3.25% | $-1.51 |
| 2026-12-03T13:17 | FILUSDT | surge | STOP | 3.0 | -3.25% | $-1.54 |
| 2026-12-03T13:17 | ORDIUSDT | surge | STOP | 9.5 | -3.25% | $-1.56 |
| 2026-12-03T13:17 | SENTUSDT | surge | STOP | 9.2 | -3.25% | $-1.54 |
| 2026-12-03T13:17 | BOMEUSDT | surge | STOP | 10.5 | -3.25% | $-1.49 |
| 2026-12-03T13:17 | AMZNBUSDT | surge | STOP | 23.2 | -3.25% | $-1.49 |
| 2026-12-03T13:17 | LTCUSDT | bottom | STOP | 17.5 | -3.25% | $-1.49 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-05T23:08 | LINEAUSDT | surge | 0.001602 | 0.001586 | -1.00% |
| 2026-12-05T23:08 | TRXUSDT | bottom | 0.2549 | 0.2568 | +0.75% |
| 2026-12-06T00:45 | WUSDT | surge | 0.00702 | 0.00713 | +1.57% |
| 2026-12-06T00:45 | PYTHUSDT | surge | 0.03927 | 0.03985 | +1.48% |
| 2026-12-06T01:17 | SUSDT | surge | 0.02462 | 0.0247 | +0.32% |
| 2026-12-06T01:17 | MEGAUSDT | surge | 0.03924 | 0.03893 | -0.79% |
| 2026-12-06T01:17 | NIGHTUSDT | bottom | 0.04234 | 0.04322 | +2.08% |
| 2026-12-06T01:50 | RWUSDUSDT | bottom | 1 | 1.0001 | +0.01% |
| 2026-12-06T02:38 | APTUSDT | surge | 0.3289 | 0.3305 | +0.49% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
