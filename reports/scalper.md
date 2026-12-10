# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-10T03:14:10+00:00 · runs 7482 · equity **$488.63** (-51.14%) · cash $0.00 · open 10/10 · round trips 2483

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-510.79 · worst day $-50.94 · trades/day 25.9

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2122 | 49% | -0.28% | 46% | 47% | 7% |
| bottom | 361 | 45% | -0.33% | 40% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-10T02:53 | ARUSDT | surge | STOP | 2.5 | -3.25% | $-1.46 |
| 2026-12-10T02:53 | IOTAUSDT | surge | STOP | 2.5 | -3.25% | $-1.54 |
| 2026-12-10T02:53 | BNCBUSDT | surge | STOP | 6.2 | -3.25% | $-1.50 |
| 2026-12-10T02:53 | AMZNBUSDT | surge | TIME | 24.0 | -1.12% | $-0.47 |
| 2026-12-09T17:06 | TAOUSDT | bottom | TIME | 24.0 | -0.12% | $-0.05 |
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

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-09T12:59 | BNBUSDT | surge | 455.79 | 450.21 | -1.22% |
| 2026-12-09T13:34 | BTTCUSDT | surge | 3.4e-07 | 3.5e-07 | +2.94% |
| 2026-12-09T15:20 | EWYBUSDT | surge | 149.95 | 148.73 | -0.81% |
| 2026-12-09T15:20 | DODOUSDT | surge | 0.03773 | 0.03722 | -1.35% |
| 2026-12-09T16:31 | SPCXBUSDT | surge | 138.33 | 137.09 | -0.90% |
| 2026-12-10T02:53 | KITEUSDT | surge | 0.1132 | 0.1122 | -0.88% |
| 2026-12-10T02:53 | LAUSDT | surge | 0.0327 | 0.0331 | +1.22% |
| 2026-12-10T02:53 | RWUSDUSDT | bottom | 0.9999 | 0.9999 | +0.00% |
| 2026-12-10T03:12 | BIOUSDT | surge | 0.01348 | 0.01344 | -0.30% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
