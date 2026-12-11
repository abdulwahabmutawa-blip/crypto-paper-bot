# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-11T10:31:55+00:00 · runs 7528 · equity **$493.37** (-50.66%) · cash $137.20 · open 7/10 · round trips 2499

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-507.75 · worst day $-50.94 · trades/day 25.8

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2136 | 49% | -0.28% | 46% | 46% | 7% |
| bottom | 363 | 45% | -0.32% | 40% | 42% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-11T10:30 | STRKUSDT | bottom | TARGET | 0.5 | +2.75% | $+1.23 |
| 2026-12-11T10:30 | DIAUSDT | surge | TARGET | 0.5 | +2.75% | $+1.23 |
| 2026-12-11T10:14 | SENTUSDT | surge | TARGET | 0.0 | +2.75% | $+1.23 |
| 2026-12-11T09:07 | RWUSDUSDT | bottom | TIME | 24.0 | -0.23% | $-0.10 |
| 2026-12-10T17:58 | CHIPUSDT | surge | STOP | 2.8 | -3.25% | $-1.50 |
| 2026-12-10T17:58 | EULUSDT | surge | STOP | 6.0 | -3.25% | $-1.42 |
| 2026-12-10T17:58 | KITEUSDT | surge | TARGET | 10.8 | +2.75% | $+1.21 |
| 2026-12-10T17:58 | SPCXBUSDT | surge | TARGET | 22.2 | +2.75% | $+1.20 |
| 2026-12-10T17:58 | DODOUSDT | surge | STOP | 17.5 | -3.25% | $-1.50 |
| 2026-12-10T17:58 | EWYBUSDT | surge | TIME | 24.0 | -2.40% | $-1.11 |
| 2026-12-10T17:58 | BTTCUSDT | surge | TIME | 24.0 | +2.69% | $+1.24 |
| 2026-12-10T17:58 | BNBUSDT | surge | TIME | 24.0 | -1.94% | $-0.89 |
| 2026-12-10T06:44 | CKBUSDT | surge | TARGET | 0.5 | +2.75% | $+1.24 |
| 2026-12-10T05:51 | CHIPUSDT | surge | TARGET | 1.8 | +2.75% | $+1.20 |
| 2026-12-10T03:47 | BIOUSDT | surge | STOP | 0.5 | -3.25% | $-1.42 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-11T09:57 | ONGUSDT | surge | 0.05327 | 0.05405 | +1.46% |
| 2026-12-11T09:57 | JSTUSDT | surge | 0.14573 | 0.14615 | +0.29% |
| 2026-12-11T09:57 | LUNCUSDT | surge | 3.902e-05 | 3.934e-05 | +0.82% |
| 2026-12-11T09:57 | CKBUSDT | bottom | 0.001292 | 0.001305 | +1.01% |
| 2026-12-11T09:57 | SAPIENUSDT | bottom | 0.0327 | 0.03243 | -0.83% |
| 2026-12-11T10:14 | NMRUSDT | surge | 8.23 | 8.21 | -0.24% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
