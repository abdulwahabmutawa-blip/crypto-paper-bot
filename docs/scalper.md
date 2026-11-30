# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-11-30T13:35:54+00:00 · runs 7076 · equity **$492.99** (-50.70%) · cash $0.00 · open 10/10 · round trips 2313

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.30%/trade · realized $-505.38 · worst day $-50.94 · trades/day 26.6

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 1982 | 48% | -0.29% | 46% | 47% | 7% |
| bottom | 331 | 44% | -0.40% | 39% | 43% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-11-30T11:11 | SKYUSDT | surge | TARGET | 0.2 | +2.75% | $+1.22 |
| 2026-11-30T11:11 | SKHYBUSDT | surge | TARGET | 7.5 | +2.75% | $+1.25 |
| 2026-11-30T11:11 | SNDKBUSDT | surge | TARGET | 21.2 | +2.75% | $+1.23 |
| 2026-11-30T10:39 | ANTBUSDT | surge | TARGET | 6.8 | +2.75% | $+1.26 |
| 2026-11-30T10:39 | ZAMAUSDT | surge | STOP | 8.5 | -3.25% | $-1.40 |
| 2026-11-30T10:39 | NVDABUSDT | surge | TIME | 24.0 | +0.54% | $+0.24 |
| 2026-11-30T06:31 | EWYBUSDT | surge | TARGET | 16.8 | +2.75% | $+1.23 |
| 2026-11-30T03:37 | HYPEUSDT | surge | TARGET | 1.8 | +2.75% | $+1.22 |
| 2026-11-30T03:21 | LDOUSDT | bottom | TARGET | 4.0 | +2.75% | $+1.22 |
| 2026-11-30T01:46 | SNXXBUSDT | surge | STOP | 0.0 | -3.25% | $-1.45 |
| 2026-11-30T01:30 | MUBUSDT | surge | TARGET | 12.0 | +2.75% | $+1.24 |
| 2026-11-30T00:42 | THEUSDT | bottom | STOP | 1.0 | -3.25% | $-1.42 |
| 2026-11-30T00:42 | SENTUSDT | bottom | TARGET | 1.0 | +2.75% | $+1.20 |
| 2026-11-29T23:19 | AVAUSDT | surge | STOP | 1.2 | -3.25% | $-1.44 |
| 2026-11-29T23:19 | MUBARAKUSDT | surge | STOP | 4.0 | -3.25% | $-1.50 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-11-29T14:41 | NBISBUSDT | surge | 91.37 | 90.04 | -1.46% |
| 2026-11-29T14:58 | QQQBUSDT | surge | 656.42 | 654.98 | -0.22% |
| 2026-11-30T01:30 | MUBUSDT | surge | 670.94 | 674.17 | +0.48% |
| 2026-11-30T06:31 | TSLABUSDT | surge | 409.47 | 413.28 | +0.93% |
| 2026-11-30T10:39 | ANTBUSDT | surge | 96.81 | 96.63 | -0.19% |
| 2026-11-30T10:39 | 币安人生USDT | surge | 0.457 | 0.4594 | +0.53% |
| 2026-11-30T11:11 | SKHYBUSDT | surge | 128.6 | 126.35 | -1.75% |
| 2026-11-30T11:11 | SKYUSDT | surge | 0.04956 | 0.04893 | -1.27% |
| 2026-11-30T11:11 | MUBARAKUSDT | surge | 0.0233 | 0.02317 | -0.56% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
