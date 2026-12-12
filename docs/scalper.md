# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-12T19:40:47+00:00 · runs 7574 · equity **$490.59** (-50.94%) · cash $134.02 · open 7/10 · round trips 2520

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-510.68 · worst day $-50.94 · trades/day 25.7

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2151 | 49% | -0.28% | 46% | 47% | 7% |
| bottom | 369 | 46% | -0.31% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-12T19:05 | GIGGLEUSDT | surge | STOP | 0.2 | -3.25% | $-1.46 |
| 2026-12-12T17:40 | GIGGLEUSDT | surge | TARGET | 0.0 | +2.75% | $+1.23 |
| 2026-12-12T17:23 | STRKUSDT | bottom | STOP | 2.2 | -3.25% | $-1.52 |
| 2026-12-12T17:23 | SKYUSDT | surge | STOP | 3.5 | -3.25% | $-1.50 |
| 2026-12-12T17:23 | SPKUSDT | surge | STOP | 2.2 | -3.25% | $-1.50 |
| 2026-12-12T17:23 | AVAXUSDT | surge | STOP | 8.8 | -3.25% | $-1.51 |
| 2026-12-12T17:23 | ENAUSDT | surge | STOP | 4.8 | -3.25% | $-1.50 |
| 2026-12-12T17:23 | LUNCUSDT | surge | TIME | 24.0 | -0.99% | $-0.44 |
| 2026-12-12T08:23 | ARBUSDT | surge | STOP | 2.8 | -3.25% | $-1.51 |
| 2026-12-12T08:07 | BREVUSDT | bottom | TARGET | 5.2 | +2.75% | $+1.25 |
| 2026-12-12T07:18 | BLURUSDT | bottom | STOP | 4.5 | -3.25% | $-1.48 |
| 2026-12-12T07:02 | SPKUSDT | surge | TARGET | 2.5 | +2.75% | $+1.27 |
| 2026-12-12T05:57 | MARSCOINUSDT | surge | STOP | 1.0 | -3.25% | $-1.50 |
| 2026-12-12T05:08 | AVAXUSDT | surge | TARGET | 2.2 | +2.75% | $+1.25 |
| 2026-12-12T04:03 | XPLUSDT | surge | TARGET | 1.2 | +2.75% | $+1.25 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-12T03:14 | AAVEUSDT | bottom | 87.39 | 89.49 | +2.40% |
| 2026-12-12T07:18 | FETUSDT | bottom | 0.0849 | 0.0849 | +0.00% |
| 2026-12-12T17:23 | ALGOUSDT | bottom | 0.0966 | 0.0953 | -1.35% |
| 2026-12-12T17:40 | WINUSDT | surge | 6.328e-05 | 6.55e-05 | +3.51% |
| 2026-12-12T19:05 | ALLOUSDT | surge | 0.142 | 0.139 | -2.11% |
| 2026-12-12T19:39 | QNTUSDT | surge | 115.64 | 116.01 | +0.32% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
