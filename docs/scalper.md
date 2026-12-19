# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-19T18:30:10+00:00 · runs 7959 · equity **$467.73** (-53.23%) · cash $0.00 · open 10/10 · round trips 2640

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-531.46 · worst day $-50.94 · trades/day 25.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2250 | 49% | -0.28% | 46% | 47% | 8% |
| bottom | 390 | 46% | -0.31% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-19T17:19 | WLFIUSDT | surge | STOP | 0.2 | -3.25% | $-1.34 |
| 2026-12-19T17:02 | NBISBUSDT | surge | TIME | 24.0 | +0.56% | $+0.24 |
| 2026-12-19T16:45 | PROMUSDT | surge | STOP | 0.2 | -3.25% | $-1.38 |
| 2026-12-19T16:28 | SPYBUSDT | surge | TIME | 24.0 | +0.33% | $+0.15 |
| 2026-12-19T16:11 | WLFIUSDT | surge | TARGET | 0.5 | +2.75% | $+1.14 |
| 2026-12-19T15:36 | TSLABUSDT | surge | TIME | 24.0 | +1.19% | $+0.52 |
| 2026-12-19T15:19 | WLFIUSDT | surge | TARGET | 5.2 | +2.75% | $+1.11 |
| 2026-12-19T14:44 | RESOLVUSDT | surge | TARGET | 0.0 | +2.75% | $+1.04 |
| 2026-12-19T14:27 | NIGHTUSDT | surge | STOP | 6.5 | -3.25% | $-1.27 |
| 2026-12-19T09:58 | WLFIUSDT | surge | TARGET | 1.8 | +2.75% | $+1.08 |
| 2026-12-19T08:13 | BEAMXUSDT | surge | STOP | 17.2 | -3.25% | $-1.32 |
| 2026-12-19T07:33 | WLFIUSDT | surge | TARGET | 22.2 | +2.75% | $+1.04 |
| 2026-12-19T00:52 | AVNTUSDT | surge | TIME | 24.0 | +0.10% | $+0.04 |
| 2026-12-19T00:00 | RWUSDUSDT | bottom | TIME | 24.0 | -0.26% | $-0.11 |
| 2026-12-18T22:15 | OGUSDT | surge | TIME | 24.0 | -0.56% | $-0.23 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-18T21:58 | QNTBUSDT | surge | 67.62 | 67.57 | -0.07% |
| 2026-12-18T22:15 | CRWVBUSDT | surge | 55.99 | 56.28 | +0.52% |
| 2026-12-19T00:00 | ANTBUSDT | surge | 153.2 | 153.14 | -0.04% |
| 2026-12-19T00:52 | SPCXBUSDT | surge | 154.71 | 156.61 | +1.23% |
| 2026-12-19T14:44 | MAGICUSDT | surge | 0.0809 | 0.0803 | -0.74% |
| 2026-12-19T15:36 | MUBARAKUSDT | surge | 0.02966 | 0.02913 | -1.79% |
| 2026-12-19T16:28 | EIGENUSDT | surge | 0.0804 | 0.0804 | +0.00% |
| 2026-12-19T17:02 | VETUSDT | surge | 0.004498 | 0.004469 | -0.64% |
| 2026-12-19T17:19 | MORPHOUSDT | surge | 1.732 | 1.726 | -0.35% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
