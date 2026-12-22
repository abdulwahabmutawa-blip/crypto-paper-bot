# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-22T20:55:41+00:00 · runs 8228 · equity **$463.31** (-53.67%) · cash $0.00 · open 10/10 · round trips 2724

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-541.02 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2325 | 49% | -0.28% | 46% | 46% | 8% |
| bottom | 399 | 46% | -0.31% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-22T20:54 | ENAUSDT | bottom | TARGET | 6.5 | +2.75% | $+1.15 |
| 2026-12-22T20:37 | ALGOUSDT | surge | TARGET | 4.2 | +2.75% | $+1.16 |
| 2026-12-22T18:06 | BANKUSDT | surge | TARGET | 0.5 | +2.75% | $+1.08 |
| 2026-12-22T16:59 | MSTRBUSDT | surge | STOP | 1.2 | -3.25% | $-1.32 |
| 2026-12-22T16:59 | AIGENSYNUSDT | surge | STOP | 1.2 | -3.25% | $-1.32 |
| 2026-12-22T16:09 | ALGOUSDT | surge | TARGET | 2.8 | +2.75% | $+1.16 |
| 2026-12-22T15:18 | PROMUSDT | surge | STOP | 0.2 | -3.25% | $-1.35 |
| 2026-12-22T15:18 | BARDUSDT | surge | STOP | 0.8 | -3.25% | $-1.35 |
| 2026-12-22T14:12 | ZKUSDT | bottom | STOP | 13.0 | -3.25% | $-1.32 |
| 2026-12-22T12:14 | BANKUSDT | surge | TARGET | 0.2 | +2.75% | $+1.16 |
| 2026-12-22T11:58 | SOXSBUSDT | surge | TARGET | 3.5 | +2.75% | $+1.11 |
| 2026-12-22T11:23 | BANKUSDT | surge | TARGET | 0.0 | +2.75% | $+1.15 |
| 2026-12-22T11:23 | WLDUSDT | surge | TARGET | 0.8 | +2.75% | $+1.14 |
| 2026-12-22T10:19 | BANKUSDT | surge | TARGET | 0.2 | +2.75% | $+1.15 |
| 2026-12-22T10:03 | FOGOUSDT | surge | STOP | 0.0 | -3.25% | $-1.36 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-22T00:51 | TRXUSDT | bottom | 0.2771 | 0.281 | +1.41% |
| 2026-12-22T08:08 | MUBUSDT | bottom | 771.78 | 771.4 | -0.05% |
| 2026-12-22T11:23 | ASTERUSDT | surge | 0.3967 | 0.3977 | +0.25% |
| 2026-12-22T14:45 | SOXSBUSDT | surge | 38.6 | 37.72 | -2.28% |
| 2026-12-22T16:09 | SOMIUSDT | surge | 0.1454 | 0.1496 | +2.89% |
| 2026-12-22T16:59 | FLUXUSDT | surge | 0.0372 | 0.0392 | +5.38% |
| 2026-12-22T18:40 | WUSDT | surge | 0.00629 | 0.00636 | +1.11% |
| 2026-12-22T20:37 | BNCBUSDT | surge | 2.89 | 2.91 | +0.69% |
| 2026-12-22T20:54 | PEPEUSDT | surge | 4.01e-06 | 4.06e-06 | +1.25% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
