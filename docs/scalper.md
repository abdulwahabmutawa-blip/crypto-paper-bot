# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-22T15:03:44+00:00 · runs 8210 · equity **$458.43** (-54.16%) · cash $41.65 · open 9/10 · round trips 2716

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-540.21 · worst day $-50.94 · trades/day 25.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2318 | 49% | -0.28% | 46% | 46% | 8% |
| bottom | 398 | 45% | -0.32% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-22T14:12 | ZKUSDT | bottom | STOP | 13.0 | -3.25% | $-1.32 |
| 2026-12-22T12:14 | BANKUSDT | surge | TARGET | 0.2 | +2.75% | $+1.16 |
| 2026-12-22T11:58 | SOXSBUSDT | surge | TARGET | 3.5 | +2.75% | $+1.11 |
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

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-22T00:51 | TRXUSDT | bottom | 0.2771 | 0.2793 | +0.79% |
| 2026-12-22T08:08 | MUBUSDT | bottom | 771.78 | 763.91 | -1.02% |
| 2026-12-22T11:23 | ASTERUSDT | surge | 0.3967 | 0.3915 | -1.31% |
| 2026-12-22T13:05 | ALGOUSDT | surge | 0.103 | 0.1022 | -0.78% |
| 2026-12-22T14:12 | ENAUSDT | bottom | 0.1162 | 0.1172 | +0.86% |
| 2026-12-22T14:28 | BARDUSDT | surge | 0.0806 | 0.0787 | -2.36% |
| 2026-12-22T14:45 | PROMUSDT | surge | 3.74 | 3.704 | -0.96% |
| 2026-12-22T14:45 | SOXSBUSDT | surge | 38.6 | 39.18 | +1.50% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
