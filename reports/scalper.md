# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-11-30T15:28:10+00:00 · runs 7083 · equity **$495.66** (-50.43%) · cash $0.00 · open 10/10 · round trips 2322

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.30%/trade · realized $-503.82 · worst day $-50.94 · trades/day 26.7

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 1989 | 48% | -0.29% | 46% | 47% | 7% |
| bottom | 333 | 45% | -0.38% | 39% | 43% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-11-30T11:11 | SKHYBUSDT | surge | TARGET | 7.5 | +2.75% | $+1.25 |
| 2026-11-30T11:11 | SNDKBUSDT | surge | TARGET | 21.2 | +2.75% | $+1.23 |
| 2026-11-30T10:39 | ANTBUSDT | surge | TARGET | 6.8 | +2.75% | $+1.26 |
| 2026-11-30T10:39 | ZAMAUSDT | surge | STOP | 8.5 | -3.25% | $-1.40 |
| 2026-11-30T10:39 | NVDABUSDT | surge | TIME | 24.0 | +0.54% | $+0.24 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-11-30T06:31 | TSLABUSDT | surge | 409.47 | 406.84 | -0.64% |
| 2026-11-30T10:39 | 币安人生USDT | surge | 0.457 | 0.4541 | -0.63% |
| 2026-11-30T11:11 | SKHYBUSDT | surge | 128.6 | 127.05 | -1.21% |
| 2026-11-30T11:11 | MUBARAKUSDT | surge | 0.0233 | 0.02323 | -0.30% |
| 2026-11-30T14:54 | ANTBUSDT | surge | 99.54 | 98.69 | -0.85% |
| 2026-11-30T14:54 | SPCXBUSDT | surge | 135.64 | 136.12 | +0.35% |
| 2026-11-30T14:54 | GOOGLBUSDT | surge | 283.38 | 286.24 | +1.01% |
| 2026-11-30T15:10 | JSTUSDT | surge | 0.16398 | 0.16709 | +1.90% |
| 2026-11-30T15:10 | FETUSDT | bottom | 0.1187 | 0.1178 | -0.76% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
