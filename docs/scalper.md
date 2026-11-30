# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-11-30T14:56:08+00:00 · runs 7081 · equity **$494.56** (-50.54%) · cash $0.00 · open 10/10 · round trips 2320

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.30%/trade · realized $-502.14 · worst day $-50.94 · trades/day 26.7

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 1987 | 48% | -0.29% | 46% | 47% | 7% |
| bottom | 333 | 45% | -0.38% | 39% | 43% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-11-30T06:31 | EWYBUSDT | surge | TARGET | 16.8 | +2.75% | $+1.23 |
| 2026-11-30T03:37 | HYPEUSDT | surge | TARGET | 1.8 | +2.75% | $+1.22 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-11-29T14:58 | QQQBUSDT | surge | 656.42 | 657.51 | +0.17% |
| 2026-11-30T06:31 | TSLABUSDT | surge | 409.47 | 405.41 | -0.99% |
| 2026-11-30T10:39 | 币安人生USDT | surge | 0.457 | 0.4526 | -0.96% |
| 2026-11-30T11:11 | SKHYBUSDT | surge | 128.6 | 127.7 | -0.70% |
| 2026-11-30T11:11 | MUBARAKUSDT | surge | 0.0233 | 0.02334 | +0.17% |
| 2026-11-30T14:54 | ANTBUSDT | surge | 99.54 | 98.48 | -1.06% |
| 2026-11-30T14:54 | SPCXBUSDT | surge | 135.64 | 137 | +1.00% |
| 2026-11-30T14:54 | GOOGLBUSDT | surge | 283.38 | 283.35 | -0.01% |
| 2026-11-30T14:54 | SNXXBUSDT | surge | 2.29 | 2.18 | -4.80% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
