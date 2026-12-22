# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-22T11:42:55+00:00 · runs 8198 · equity **$459.43** (-54.06%) · cash $126.36 · open 7/10 · round trips 2713

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-541.15 · worst day $-50.94 · trades/day 25.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2316 | 49% | -0.28% | 46% | 47% | 8% |
| bottom | 397 | 46% | -0.31% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-22T11:23 | BANKUSDT | surge | TARGET | 0.0 | +2.75% | $+1.15 |
| 2026-12-22T11:23 | WLDUSDT | surge | TARGET | 0.8 | +2.75% | $+1.14 |
| 2026-12-22T10:19 | BANKUSDT | surge | TARGET | 0.2 | +2.75% | $+1.15 |
| 2026-12-22T10:03 | FOGOUSDT | surge | STOP | 0.0 | -3.25% | $-1.36 |
| 2026-12-22T09:47 | NILUSDT | surge | TARGET | 0.5 | +2.75% | $+1.13 |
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

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-22T00:51 | ZKUSDT | bottom | 0.00587 | 0.00585 | -0.34% |
| 2026-12-22T00:51 | TRXUSDT | bottom | 0.2771 | 0.2793 | +0.79% |
| 2026-12-22T08:08 | SOXSBUSDT | surge | 36.81 | 37.77 | +2.61% |
| 2026-12-22T08:08 | MUBUSDT | bottom | 771.78 | 767.64 | -0.54% |
| 2026-12-22T11:23 | ASTERUSDT | surge | 0.3967 | 0.3956 | -0.28% |
| 2026-12-22T11:41 | BANKUSDT | surge | 0.0133 | 0.0132 | -0.75% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
