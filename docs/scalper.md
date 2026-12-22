# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-22T17:01:36+00:00 · runs 8217 · equity **$455.62** (-54.44%) · cash $0.00 · open 10/10 · round trips 2721

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-544.40 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2323 | 49% | -0.28% | 46% | 47% | 8% |
| bottom | 398 | 45% | -0.32% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-12-22T09:47 | NILUSDT | surge | TARGET | 0.5 | +2.75% | $+1.13 |
| 2026-12-22T09:30 | BANKUSDT | surge | TARGET | 0.0 | +2.75% | $+1.13 |
| 2026-12-22T09:30 | WLDUSDT | surge | TARGET | 0.5 | +2.75% | $+1.11 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-22T00:51 | TRXUSDT | bottom | 0.2771 | 0.2787 | +0.58% |
| 2026-12-22T08:08 | MUBUSDT | bottom | 771.78 | 769.99 | -0.23% |
| 2026-12-22T11:23 | ASTERUSDT | surge | 0.3967 | 0.3897 | -1.76% |
| 2026-12-22T14:12 | ENAUSDT | bottom | 0.1162 | 0.1164 | +0.17% |
| 2026-12-22T14:45 | SOXSBUSDT | surge | 38.6 | 38.83 | +0.60% |
| 2026-12-22T16:09 | SOMIUSDT | surge | 0.1454 | 0.1461 | +0.48% |
| 2026-12-22T16:09 | ALGOUSDT | surge | 0.1049 | 0.1044 | -0.48% |
| 2026-12-22T16:59 | FLUXUSDT | surge | 0.0372 | 0.0372 | +0.00% |
| 2026-12-22T16:59 | BANKUSDT | surge | 0.0132 | 0.0133 | +0.76% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
