# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-09T16:33:13+00:00 · runs 7477 · equity **$494.09** (-50.59%) · cash $0.00 · open 10/10 · round trips 2478

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-505.77 · worst day $-50.94 · trades/day 26.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2118 | 49% | -0.28% | 46% | 47% | 7% |
| bottom | 360 | 46% | -0.33% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-09T16:31 | WLFIUSDT | surge | TARGET | 3.8 | +2.75% | $+1.17 |
| 2026-12-09T15:20 | PEPEUSDT | bottom | TARGET | 3.2 | +2.75% | $+1.23 |
| 2026-12-09T15:20 | DODOUSDT | surge | TARGET | 3.2 | +2.75% | $+1.23 |
| 2026-12-09T14:45 | HBARUSDT | bottom | TARGET | 9.5 | +2.75% | $+1.27 |
| 2026-12-09T13:34 | HYPEUSDT | surge | TARGET | 1.2 | +2.75% | $+1.23 |
| 2026-12-09T12:59 | SENTUSDT | surge | TARGET | 0.5 | +2.75% | $+1.23 |
| 2026-12-09T12:59 | BNCBUSDT | surge | TARGET | 0.5 | +2.75% | $+1.23 |
| 2026-12-09T12:24 | MMTUSDT | surge | STOP | 18.8 | -3.25% | $-1.43 |
| 2026-12-09T11:48 | FFUSDT | surge | TARGET | 0.0 | +2.75% | $+1.24 |
| 2026-12-09T11:48 | OPGUSDT | surge | STOP | 5.2 | -3.25% | $-1.56 |
| 2026-12-09T11:48 | MONUSDT | bottom | STOP | 13.8 | -3.25% | $-1.46 |
| 2026-12-09T11:48 | RAREUSDT | surge | STOP | 17.0 | -3.25% | $-1.40 |
| 2026-12-09T11:48 | SKHYBUSDT | surge | TIME | 24.0 | -2.59% | $-1.22 |
| 2026-12-09T05:44 | EWYBUSDT | surge | TIME | 24.0 | -1.31% | $-0.60 |
| 2026-12-09T05:10 | KITEUSDT | surge | TIME | 24.0 | +0.77% | $+0.35 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-08T16:48 | TAOUSDT | bottom | 151.1 | 152.5 | +0.93% |
| 2026-12-08T18:35 | AMZNBUSDT | surge | 260.51 | 258.64 | -0.72% |
| 2026-12-09T12:59 | BNCBUSDT | surge | 2.71 | 2.71 | +0.00% |
| 2026-12-09T12:59 | BNBUSDT | surge | 455.79 | 463.58 | +1.71% |
| 2026-12-09T13:34 | BTTCUSDT | surge | 3.4e-07 | 3.4e-07 | +0.00% |
| 2026-12-09T14:45 | IOTAUSDT | surge | 0.0275 | 0.0271 | -1.45% |
| 2026-12-09T15:20 | EWYBUSDT | surge | 149.95 | 149.01 | -0.63% |
| 2026-12-09T15:20 | DODOUSDT | surge | 0.03773 | 0.03768 | -0.13% |
| 2026-12-09T16:31 | SPCXBUSDT | surge | 138.33 | 138.32 | -0.01% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
