# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-10T06:29:17+00:00 · runs 7493 · equity **$490.70** (-50.93%) · cash $0.00 · open 10/10 · round trips 2486

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-509.80 · worst day $-50.94 · trades/day 25.9

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2125 | 49% | -0.28% | 46% | 47% | 7% |
| bottom | 361 | 45% | -0.33% | 40% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-10T05:51 | CHIPUSDT | surge | TARGET | 1.8 | +2.75% | $+1.20 |
| 2026-12-10T03:47 | BIOUSDT | surge | STOP | 0.5 | -3.25% | $-1.42 |
| 2026-12-10T03:29 | LAUSDT | surge | TARGET | 0.5 | +2.75% | $+1.21 |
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

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-09T12:59 | BNBUSDT | surge | 455.79 | 449.72 | -1.33% |
| 2026-12-09T13:34 | BTTCUSDT | surge | 3.4e-07 | 3.5e-07 | +2.94% |
| 2026-12-09T15:20 | EWYBUSDT | surge | 149.95 | 148.6 | -0.90% |
| 2026-12-09T15:20 | DODOUSDT | surge | 0.03773 | 0.03711 | -1.64% |
| 2026-12-09T16:31 | SPCXBUSDT | surge | 138.33 | 137.74 | -0.43% |
| 2026-12-10T02:53 | KITEUSDT | surge | 0.1132 | 0.1144 | +1.06% |
| 2026-12-10T02:53 | RWUSDUSDT | bottom | 0.9999 | 1.0001 | +0.02% |
| 2026-12-10T03:47 | EULUSDT | surge | 0.743 | 0.747 | +0.54% |
| 2026-12-10T05:51 | CKBUSDT | surge | 0.001436 | 0.001449 | +0.91% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
