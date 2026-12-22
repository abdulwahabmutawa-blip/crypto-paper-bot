# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-22T08:59:08+00:00 · runs 8191 · equity **$453.29** (-54.67%) · cash $40.36 · open 9/10 · round trips 2703

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.30%/trade · realized $-549.94 · worst day $-50.94 · trades/day 25.0

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2306 | 48% | -0.29% | 46% | 47% | 8% |
| bottom | 397 | 46% | -0.31% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-22T07:02 | BCHUSDT | surge | STOP | 3.5 | -3.25% | $-1.30 |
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

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-22T00:51 | ZKUSDT | bottom | 0.00587 | 0.00586 | -0.17% |
| 2026-12-22T00:51 | TRXUSDT | bottom | 0.2771 | 0.278 | +0.32% |
| 2026-12-22T08:08 | SOXSBUSDT | surge | 36.81 | 36.79 | -0.05% |
| 2026-12-22T08:08 | MUBUSDT | bottom | 771.78 | 774.67 | +0.37% |
| 2026-12-22T08:24 | NILUSDT | surge | 0.03533 | 0.03597 | +1.81% |
| 2026-12-22T08:41 | BANKUSDT | surge | 0.0128 | 0.0131 | +2.34% |
| 2026-12-22T08:41 | FOGOUSDT | surge | 0.00132 | 0.00135 | +2.27% |
| 2026-12-22T08:57 | WLDUSDT | surge | 0.2467 | 0.2494 | +1.09% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
