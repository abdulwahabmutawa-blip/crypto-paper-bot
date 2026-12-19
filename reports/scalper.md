# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-19T23:02:05+00:00 · runs 7976 · equity **$470.70** (-52.93%) · cash $0.00 · open 10/10 · round trips 2648

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-529.30 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2258 | 49% | -0.28% | 46% | 46% | 8% |
| bottom | 390 | 46% | -0.31% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-19T23:00 | EIGENUSDT | surge | TARGET | 0.8 | +2.75% | $+1.23 |
| 2026-12-19T22:44 | CRWVBUSDT | surge | TIME | 24.0 | +0.41% | $+0.17 |
| 2026-12-19T22:11 | ENAUSDT | surge | TARGET | 0.5 | +2.75% | $+1.12 |
| 2026-12-19T22:11 | EIGENUSDT | surge | TARGET | 5.5 | +2.75% | $+1.27 |
| 2026-12-19T22:11 | QNTBUSDT | surge | TIME | 24.0 | -0.24% | $-0.11 |
| 2026-12-19T21:21 | ENAUSDT | surge | TARGET | 2.0 | +2.75% | $+1.18 |
| 2026-12-19T21:21 | MAGICUSDT | surge | STOP | 6.5 | -3.25% | $-1.26 |
| 2026-12-19T19:02 | MUBARAKUSDT | surge | STOP | 3.2 | -3.25% | $-1.44 |
| 2026-12-19T17:19 | WLFIUSDT | surge | STOP | 0.2 | -3.25% | $-1.34 |
| 2026-12-19T17:02 | NBISBUSDT | surge | TIME | 24.0 | +0.56% | $+0.24 |
| 2026-12-19T16:45 | PROMUSDT | surge | STOP | 0.2 | -3.25% | $-1.38 |
| 2026-12-19T16:28 | SPYBUSDT | surge | TIME | 24.0 | +0.33% | $+0.15 |
| 2026-12-19T16:11 | WLFIUSDT | surge | TARGET | 0.5 | +2.75% | $+1.14 |
| 2026-12-19T15:36 | TSLABUSDT | surge | TIME | 24.0 | +1.19% | $+0.52 |
| 2026-12-19T15:19 | WLFIUSDT | surge | TARGET | 5.2 | +2.75% | $+1.11 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-19T00:00 | ANTBUSDT | surge | 153.2 | 154.51 | +0.86% |
| 2026-12-19T00:52 | SPCXBUSDT | surge | 154.71 | 156.01 | +0.84% |
| 2026-12-19T17:02 | VETUSDT | surge | 0.004498 | 0.004516 | +0.40% |
| 2026-12-19T17:19 | MORPHOUSDT | surge | 1.732 | 1.708 | -1.39% |
| 2026-12-19T21:21 | PENDLEUSDT | surge | 0.96 | 0.964 | +0.42% |
| 2026-12-19T22:11 | PYTHUSDT | surge | 0.04596 | 0.04532 | -1.39% |
| 2026-12-19T22:11 | SHELLUSDT | surge | 0.03227 | 0.03236 | +0.28% |
| 2026-12-19T22:44 | QNTUSDT | surge | 124.32 | 124.26 | -0.05% |
| 2026-12-19T23:00 | XPLUSDT | surge | 0.02636 | 0.02636 | +0.00% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
