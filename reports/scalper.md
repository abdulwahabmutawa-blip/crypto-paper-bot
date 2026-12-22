# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-22T23:43:46+00:00 · runs 8238 · equity **$466.33** (-53.37%) · cash $0.00 · open 10/10 · round trips 2735

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-530.86 · worst day $-50.94 · trades/day 25.3

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2336 | 49% | -0.27% | 46% | 46% | 8% |
| bottom | 399 | 46% | -0.31% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-22T22:34 | AEROUSDT | surge | TARGET | 0.2 | +2.75% | $+1.14 |
| 2026-12-22T22:34 | APTUSDT | surge | TARGET | 1.0 | +2.75% | $+1.17 |
| 2026-12-22T22:34 | FLUXUSDT | surge | TARGET | 1.2 | +2.75% | $+1.15 |
| 2026-12-22T22:34 | PEPEUSDT | surge | TARGET | 1.5 | +2.75% | $+1.18 |
| 2026-12-22T22:01 | WUSDT | surge | TARGET | 3.2 | +2.75% | $+1.11 |
| 2026-12-22T21:44 | WLFIUSDT | surge | TARGET | 0.0 | +2.75% | $+1.17 |
| 2026-12-22T21:27 | WLFIUSDT | surge | TARGET | 0.0 | +2.75% | $+1.15 |
| 2026-12-22T21:27 | BNCBUSDT | surge | TARGET | 0.5 | +2.75% | $+1.19 |
| 2026-12-22T21:27 | SOXSBUSDT | surge | STOP | 6.2 | -3.25% | $-1.35 |
| 2026-12-22T21:10 | FLUXUSDT | surge | TARGET | 4.0 | +2.75% | $+1.08 |
| 2026-12-22T21:10 | SOMIUSDT | surge | TARGET | 4.8 | +2.75% | $+1.16 |
| 2026-12-22T20:54 | ENAUSDT | bottom | TARGET | 6.5 | +2.75% | $+1.15 |
| 2026-12-22T20:37 | ALGOUSDT | surge | TARGET | 4.2 | +2.75% | $+1.16 |
| 2026-12-22T18:06 | BANKUSDT | surge | TARGET | 0.5 | +2.75% | $+1.08 |
| 2026-12-22T16:59 | MSTRBUSDT | surge | STOP | 1.2 | -3.25% | $-1.32 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-22T00:51 | TRXUSDT | bottom | 0.2771 | 0.2831 | +2.17% |
| 2026-12-22T08:08 | MUBUSDT | bottom | 771.78 | 777.27 | +0.71% |
| 2026-12-22T11:23 | ASTERUSDT | surge | 0.3967 | 0.4017 | +1.26% |
| 2026-12-22T21:27 | CHZUSDT | surge | 0.00648 | 0.00634 | -2.16% |
| 2026-12-22T21:44 | SHIBUSDT | surge | 3.23e-06 | 3.25e-06 | +0.62% |
| 2026-12-22T22:34 | MONUSDT | surge | 0.008227 | 0.007978 | -3.03% |
| 2026-12-22T22:34 | PEPEUSDT | surge | 4.09e-06 | 3.99e-06 | -2.44% |
| 2026-12-22T22:34 | XLMUSDT | surge | 0.1166 | 0.1151 | -1.29% |
| 2026-12-22T22:34 | AAVEUSDT | surge | 94.54 | 92.52 | -2.14% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
