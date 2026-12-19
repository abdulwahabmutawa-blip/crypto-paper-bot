# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-19T15:55:35+00:00 · runs 7950 · equity **$473.26** (-52.67%) · cash $0.00 · open 10/10 · round trips 2635

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-530.27 · worst day $-50.94 · trades/day 25.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2245 | 49% | -0.28% | 46% | 47% | 8% |
| bottom | 390 | 46% | -0.31% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-12-18T21:58 | CRCLBUSDT | surge | TARGET | 6.5 | +2.75% | $+1.20 |
| 2026-12-18T16:47 | BNBUSDT | bottom | TARGET | 9.5 | +2.75% | $+1.17 |
| 2026-12-18T16:13 | TQQQBUSDT | surge | TARGET | 23.0 | +2.75% | $+1.23 |
| 2026-12-18T15:06 | STXUSDT | surge | TARGET | 10.5 | +2.75% | $+1.18 |
| 2026-12-18T15:06 | TSLABUSDT | surge | TARGET | 23.8 | +2.75% | $+1.16 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-18T16:13 | SPYBUSDT | surge | 725.19 | 729.36 | +0.58% |
| 2026-12-18T16:47 | NBISBUSDT | surge | 105.28 | 106.09 | +0.77% |
| 2026-12-18T21:58 | QNTBUSDT | surge | 67.62 | 67.65 | +0.04% |
| 2026-12-18T22:15 | CRWVBUSDT | surge | 55.99 | 56.46 | +0.84% |
| 2026-12-19T00:00 | ANTBUSDT | surge | 153.2 | 154.49 | +0.84% |
| 2026-12-19T00:52 | SPCXBUSDT | surge | 154.71 | 157.09 | +1.54% |
| 2026-12-19T14:44 | MAGICUSDT | surge | 0.0809 | 0.0816 | +0.87% |
| 2026-12-19T15:19 | WLFIUSDT | surge | 0.0072 | 0.0074 | +2.78% |
| 2026-12-19T15:36 | MUBARAKUSDT | surge | 0.02966 | 0.02971 | +0.17% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
