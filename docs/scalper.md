# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-01T00:21:34+00:00 · runs 7089 · equity **$500.85** (-49.91%) · cash $0.00 · open 10/10 · round trips 2327

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.30%/trade · realized $-500.35 · worst day $-50.94 · trades/day 26.4

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 1993 | 48% | -0.29% | 46% | 47% | 7% |
| bottom | 334 | 45% | -0.37% | 40% | 43% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-11-30T14:22 | NBISBUSDT | surge | STOP | 23.5 | -3.25% | $-1.51 |
| 2026-11-30T11:11 | SKYUSDT | surge | TARGET | 0.2 | +2.75% | $+1.22 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-11-30T06:31 | TSLABUSDT | surge | 409.47 | 412.5 | +0.74% |
| 2026-11-30T10:39 | 币安人生USDT | surge | 0.457 | 0.4618 | +1.05% |
| 2026-11-30T11:11 | SKHYBUSDT | surge | 128.6 | 129.11 | +0.40% |
| 2026-11-30T11:11 | MUBARAKUSDT | surge | 0.0233 | 0.02336 | +0.26% |
| 2026-11-30T14:54 | SPCXBUSDT | surge | 135.64 | 137.02 | +1.02% |
| 2026-11-30T15:59 | MUBUSDT | surge | 687.04 | 693.75 | +0.98% |
| 2026-11-30T23:44 | MSTRBUSDT | surge | 83.63 | 82.98 | -0.78% |
| 2026-11-30T23:44 | EWYBUSDT | surge | 146.36 | 145.54 | -0.56% |
| 2026-12-01T00:19 | NBISBUSDT | surge | 96.08 | 95.66 | -0.44% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
