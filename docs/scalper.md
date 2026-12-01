# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-01T02:22:53+00:00 · runs 7096 · equity **$506.94** (-49.31%) · cash $0.00 · open 10/10 · round trips 2329

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.30%/trade · realized $-497.86 · worst day $-50.94 · trades/day 26.5

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 1995 | 49% | -0.28% | 46% | 47% | 7% |
| bottom | 334 | 45% | -0.37% | 40% | 43% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-01T02:03 | 币安人生USDT | surge | TARGET | 15.2 | +2.75% | $+1.22 |
| 2026-12-01T01:29 | SKHYBUSDT | surge | TARGET | 14.0 | +2.75% | $+1.27 |
| 2026-12-01T00:19 | DEXEUSDT | surge | STOP | 0.5 | -3.25% | $-1.52 |
| 2026-11-30T23:44 | FETUSDT | bottom | TARGET | 7.0 | +2.75% | $+1.23 |
| 2026-11-30T23:44 | GOOGLBUSDT | surge | TARGET | 2.5 | +2.75% | $+1.27 |
| 2026-11-30T23:44 | ANTBUSDT | surge | TARGET | 2.2 | +2.75% | $+1.27 |
| 2026-11-30T15:59 | JSTUSDT | surge | TARGET | 0.5 | +2.75% | $+1.23 |
| 2026-11-30T15:10 | SNXXBUSDT | surge | STOP | 0.0 | -3.25% | $-1.50 |
| 2026-11-30T15:10 | QQQBUSDT | surge | TIME | 24.0 | -0.40% | $-0.18 |
| 2026-11-30T14:54 | CRCLBUSDT | bottom | TARGET | 0.0 | +2.75% | $+1.25 |
| 2026-11-30T14:54 | MSTRBUSDT | bottom | TARGET | 0.0 | +2.75% | $+1.25 |
| 2026-11-30T14:54 | ANTBUSDT | surge | TARGET | 4.0 | +2.75% | $+1.22 |
| 2026-11-30T14:54 | MUBUSDT | surge | TARGET | 13.0 | +2.75% | $+1.22 |
| 2026-11-30T14:38 | 2ZUSDT | surge | STOP | 0.0 | -3.25% | $-1.46 |
| 2026-11-30T14:38 | SKYUSDT | surge | TARGET | 3.2 | +2.75% | $+1.27 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-11-30T06:31 | TSLABUSDT | surge | 409.47 | 413.43 | +0.97% |
| 2026-11-30T11:11 | MUBARAKUSDT | surge | 0.0233 | 0.02386 | +2.40% |
| 2026-11-30T14:54 | SPCXBUSDT | surge | 135.64 | 137.77 | +1.57% |
| 2026-11-30T15:59 | MUBUSDT | surge | 687.04 | 707.34 | +2.95% |
| 2026-11-30T23:44 | MSTRBUSDT | surge | 83.63 | 84.51 | +1.05% |
| 2026-11-30T23:44 | EWYBUSDT | surge | 146.36 | 147.76 | +0.96% |
| 2026-12-01T00:19 | NBISBUSDT | surge | 96.08 | 96.76 | +0.71% |
| 2026-12-01T01:29 | NEOUSDT | surge | 1.588 | 1.583 | -0.31% |
| 2026-12-01T02:03 | ONGUSDT | surge | 0.05447 | 0.05454 | +0.13% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
