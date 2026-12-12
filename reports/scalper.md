# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-12T02:42:07+00:00 · runs 7544 · equity **$496.84** (-50.32%) · cash $91.12 · open 8/10 · round trips 2503

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-505.50 · worst day $-50.94 · trades/day 25.5

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2138 | 49% | -0.28% | 46% | 46% | 7% |
| bottom | 365 | 46% | -0.31% | 41% | 42% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-12T02:40 | CKBUSDT | bottom | TARGET | 7.8 | +2.75% | $+1.23 |
| 2026-12-12T02:40 | ONGUSDT | surge | STOP | 7.8 | -3.25% | $-1.45 |
| 2026-12-11T14:19 | SAPIENUSDT | bottom | TARGET | 4.2 | +2.75% | $+1.23 |
| 2026-12-11T11:19 | NMRUSDT | surge | TARGET | 1.0 | +2.75% | $+1.25 |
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

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-11T09:57 | JSTUSDT | surge | 0.14573 | 0.14978 | +2.78% |
| 2026-12-11T09:57 | LUNCUSDT | surge | 3.902e-05 | 3.881e-05 | -0.54% |
| 2026-12-12T02:40 | AVAXUSDT | surge | 5.728 | 5.737 | +0.16% |
| 2026-12-12T02:40 | XPLUSDT | surge | 0.02549 | 0.02536 | -0.51% |
| 2026-12-12T02:40 | BREVUSDT | bottom | 0.0505 | 0.0508 | +0.59% |
| 2026-12-12T02:40 | PORTALUSDT | bottom | 0.01833 | 0.01872 | +2.13% |
| 2026-12-12T02:40 | BLURUSDT | bottom | 0.00345 | 0.00347 | +0.58% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
