# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-17T21:09:27+00:00 · runs 7795 · equity **$469.35** (-53.06%) · cash $0.00 · open 10/10 · round trips 2608

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-530.03 · worst day $-50.94 · trades/day 25.3

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2220 | 49% | -0.28% | 46% | 47% | 7% |
| bottom | 388 | 46% | -0.32% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-17T21:07 | DRAMBUSDT | surge | TARGET | 5.2 | +2.75% | $+1.15 |
| 2026-12-17T21:07 | SKHYBUSDT | surge | TARGET | 5.8 | +2.75% | $+1.16 |
| 2026-12-17T18:27 | RKLBBUSDT | surge | STOP | 3.2 | -3.25% | $-1.36 |
| 2026-12-17T16:59 | MMTUSDT | surge | TARGET | 5.8 | +2.75% | $+1.20 |
| 2026-12-17T15:36 | DRAMBUSDT | surge | TARGET | 16.8 | +2.75% | $+1.12 |
| 2026-12-17T15:03 | WLFIUSDT | surge | TARGET | 5.0 | +2.75% | $+1.17 |
| 2026-12-17T15:03 | SKHYBUSDT | surge | TARGET | 16.2 | +2.75% | $+1.12 |
| 2026-12-17T15:03 | GOOGLBUSDT | surge | TARGET | 16.2 | +2.75% | $+1.12 |
| 2026-12-17T15:03 | AVGOBUSDT | surge | TARGET | 16.2 | +2.75% | $+1.12 |
| 2026-12-17T14:47 | INTCBUSDT | surge | TARGET | 16.0 | +2.75% | $+1.12 |
| 2026-12-17T14:47 | CBRSBUSDT | surge | TARGET | 16.0 | +2.75% | $+1.12 |
| 2026-12-17T10:58 | MMTUSDT | surge | TARGET | 1.0 | +2.75% | $+1.17 |
| 2026-12-17T09:48 | KAVAUSDT | surge | TARGET | 0.8 | +2.75% | $+1.15 |
| 2026-12-17T09:48 | AMDBUSDT | surge | TARGET | 11.0 | +2.75% | $+1.12 |
| 2026-12-17T08:56 | NVDABUSDT | surge | TARGET | 10.0 | +2.75% | $+1.12 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-17T06:54 | AAVEUSDT | surge | 93.03 | 94.4 | +1.47% |
| 2026-12-17T14:47 | CRWVBUSDT | surge | 51.63 | 51.24 | -0.76% |
| 2026-12-17T15:03 | WLFIUSDT | surge | 0.0066 | 0.0066 | +0.00% |
| 2026-12-17T15:03 | TSLABUSDT | surge | 380.56 | 375.83 | -1.24% |
| 2026-12-17T15:03 | AVNTUSDT | surge | 0.056 | 0.0556 | -0.71% |
| 2026-12-17T16:59 | TQQQBUSDT | surge | 50.69 | 51.04 | +0.69% |
| 2026-12-17T18:27 | NBISBUSDT | surge | 101.67 | 101.57 | -0.10% |
| 2026-12-17T21:07 | EIGENUSDT | surge | 0.0735 | 0.0738 | +0.41% |
| 2026-12-17T21:07 | DRAMBUSDT | surge | 44.3 | 43.73 | -1.29% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
