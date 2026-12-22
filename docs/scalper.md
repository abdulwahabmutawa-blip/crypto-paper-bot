# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-22T09:32:06+00:00 · runs 8193 · equity **$457.14** (-54.29%) · cash $166.20 · open 6/10 · round trips 2708

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-544.36 · worst day $-50.94 · trades/day 25.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2311 | 49% | -0.29% | 46% | 47% | 8% |
| bottom | 397 | 46% | -0.31% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-22T09:30 | BANKUSDT | surge | TARGET | 0.0 | +2.75% | $+1.13 |
| 2026-12-22T09:30 | WLDUSDT | surge | TARGET | 0.5 | +2.75% | $+1.11 |
| 2026-12-22T09:14 | FOGOUSDT | surge | TARGET | 0.2 | +2.75% | $+1.11 |
| 2026-12-22T09:14 | BANKUSDT | surge | TARGET | 0.5 | +2.75% | $+1.11 |
| 2026-12-22T09:14 | NILUSDT | surge | TARGET | 0.5 | +2.75% | $+1.11 |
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

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-22T00:51 | ZKUSDT | bottom | 0.00587 | 0.00589 | +0.34% |
| 2026-12-22T00:51 | TRXUSDT | bottom | 0.2771 | 0.2782 | +0.40% |
| 2026-12-22T08:08 | SOXSBUSDT | surge | 36.81 | 36.67 | -0.38% |
| 2026-12-22T08:08 | MUBUSDT | bottom | 771.78 | 774.66 | +0.37% |
| 2026-12-22T09:14 | NILUSDT | surge | 0.03573 | 0.03678 | +2.94% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
