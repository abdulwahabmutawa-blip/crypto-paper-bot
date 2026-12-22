# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-22T06:47:30+00:00 · runs 8183 · equity **$449.44** (-55.06%) · cash $243.74 · open 4/10 · round trips 2702

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.30%/trade · realized $-548.63 · worst day $-50.94 · trades/day 25.0

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2305 | 48% | -0.29% | 46% | 47% | 8% |
| bottom | 397 | 46% | -0.31% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-22T06:13 | NBISBUSDT | bottom | STOP | 5.0 | -3.25% | $-1.32 |
| 2026-12-22T04:45 | GTCUSDT | surge | TARGET | 0.0 | +2.75% | $+1.12 |
| 2026-12-22T04:28 | GTCUSDT | surge | TARGET | 0.2 | +2.75% | $+1.09 |
| 2026-12-22T04:28 | BMTUSDT | surge | TARGET | 0.0 | +2.75% | $+1.09 |
| 2026-12-22T04:28 | ORCLBUSDT | surge | STOP | 21.2 | -3.25% | $-1.42 |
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

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-22T00:51 | ZKUSDT | bottom | 0.00587 | 0.00576 | -1.87% |
| 2026-12-22T00:51 | TRXUSDT | bottom | 0.2771 | 0.2775 | +0.14% |
| 2026-12-22T03:21 | BCHUSDT | surge | 183.5 | 177.9 | -3.05% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
