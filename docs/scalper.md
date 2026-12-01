# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-01T16:22:17+00:00 · runs 7122 · equity **$505.19** (-49.48%) · cash $0.00 · open 10/10 · round trips 2336

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-492.87 · worst day $-50.94 · trades/day 26.5

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2002 | 49% | -0.28% | 46% | 47% | 7% |
| bottom | 334 | 45% | -0.37% | 40% | 43% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-01T12:19 | ONGUSDT | surge | STOP | 6.0 | -3.25% | $-1.48 |
| 2026-12-01T12:19 | NBISBUSDT | surge | TARGET | 10.2 | +2.75% | $+1.25 |
| 2026-12-01T12:19 | MSTRBUSDT | surge | TARGET | 9.5 | +2.75% | $+1.29 |
| 2026-12-01T12:19 | SPCXBUSDT | surge | TARGET | 20.8 | +2.75% | $+1.27 |
| 2026-12-01T12:19 | TSLABUSDT | surge | TIME | 24.0 | +0.29% | $+0.13 |
| 2026-12-01T02:55 | MUBARAKUSDT | surge | TARGET | 15.5 | +2.75% | $+1.27 |
| 2026-12-01T02:38 | MUBUSDT | surge | TARGET | 10.5 | +2.75% | $+1.26 |
| 2026-12-01T02:03 | 币安人生USDT | surge | TARGET | 15.2 | +2.75% | $+1.22 |
| 2026-12-01T01:29 | SKHYBUSDT | surge | TARGET | 14.0 | +2.75% | $+1.27 |
| 2026-12-01T00:19 | DEXEUSDT | surge | STOP | 0.5 | -3.25% | $-1.52 |
| 2026-11-30T23:44 | FETUSDT | bottom | TARGET | 7.0 | +2.75% | $+1.23 |
| 2026-11-30T23:44 | GOOGLBUSDT | surge | TARGET | 2.5 | +2.75% | $+1.27 |
| 2026-11-30T23:44 | ANTBUSDT | surge | TARGET | 2.2 | +2.75% | $+1.27 |
| 2026-11-30T15:59 | JSTUSDT | surge | TARGET | 0.5 | +2.75% | $+1.23 |
| 2026-11-30T15:10 | SNXXBUSDT | surge | STOP | 0.0 | -3.25% | $-1.50 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-11-30T23:44 | EWYBUSDT | surge | 146.36 | 147.68 | +0.90% |
| 2026-12-01T01:29 | NEOUSDT | surge | 1.588 | 1.568 | -1.26% |
| 2026-12-01T02:38 | FILUSDT | surge | 0.5326 | 0.5288 | -0.71% |
| 2026-12-01T02:55 | ORCAUSDT | surge | 1.262 | 1.243 | -1.51% |
| 2026-12-01T12:19 | COINBUSDT | surge | 111.63 | 111.52 | -0.10% |
| 2026-12-01T12:19 | STXUSDT | surge | 0.2777 | 0.2753 | -0.86% |
| 2026-12-01T12:19 | GRAMUSDT | surge | 1 | 0.996 | -0.40% |
| 2026-12-01T12:19 | INTCBUSDT | surge | 61 | 61.41 | +0.67% |
| 2026-12-01T12:19 | NVDABUSDT | surge | 159.22 | 157.87 | -0.85% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
