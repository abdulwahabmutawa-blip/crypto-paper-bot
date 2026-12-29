# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-29T18:43:12+00:00 · runs 8808 · equity **$430.28** (-56.97%) · cash $0.00 · open 10/10 · round trips 2896

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-567.00 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2473 | 48% | -0.29% | 46% | 47% | 8% |
| bottom | 423 | 47% | -0.27% | 40% | 41% | 19% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-29T18:26 | MMTUSDT | surge | TARGET | 8.2 | +2.75% | $+1.03 |
| 2026-12-29T18:10 | HYPEUSDT | bottom | STOP | 5.2 | -3.25% | $-1.30 |
| 2026-12-29T17:54 | NBISBUSDT | surge | STOP | 0.5 | -3.25% | $-1.26 |
| 2026-12-29T17:54 | 币安人生USDT | surge | TARGET | 2.8 | +2.75% | $+1.07 |
| 2026-12-29T14:48 | FILUSDT | surge | TARGET | 2.5 | +2.75% | $+1.04 |
| 2026-12-29T13:58 | ERAUSDT | surge | STOP | 16.0 | -3.25% | $-1.28 |
| 2026-12-29T13:58 | RWUSDUSDT | bottom | TIME | 24.0 | -0.24% | $-0.09 |
| 2026-12-29T13:42 | 币安人生USDT | surge | TARGET | 2.0 | +2.75% | $+1.04 |
| 2026-12-29T12:35 | PENGUUSDT | surge | TARGET | 0.5 | +2.75% | $+1.07 |
| 2026-12-29T12:02 | MEMEUSDT | surge | STOP | 0.0 | -3.25% | $-1.27 |
| 2026-12-29T11:46 | MEMEUSDT | surge | TARGET | 0.5 | +2.75% | $+1.03 |
| 2026-12-29T11:46 | PENGUUSDT | surge | TARGET | 1.2 | +2.75% | $+1.06 |
| 2026-12-29T11:29 | SFPUSDT | surge | STOP | 13.8 | -3.25% | $-1.28 |
| 2026-12-29T11:13 | UNIUSDT | surge | STOP | 5.5 | -3.25% | $-1.25 |
| 2026-12-29T10:23 | MEMEUSDT | surge | TARGET | 0.2 | +2.75% | $+1.03 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-28T21:17 | INTCBUSDT | surge | 58.41 | 57.78 | -1.08% |
| 2026-12-29T02:19 | EWYBUSDT | surge | 126.63 | 125.21 | -1.12% |
| 2026-12-29T09:49 | JSTUSDT | surge | 0.17762 | 0.18043 | +1.58% |
| 2026-12-29T13:58 | BTCUSDT | bottom | 48162.8 | 47841.4 | -0.67% |
| 2026-12-29T13:58 | XRPUSDT | bottom | 0.7515 | 0.745 | -0.86% |
| 2026-12-29T17:54 | SPCXBUSDT | surge | 158.04 | 156.27 | -1.12% |
| 2026-12-29T17:54 | BOMEUSDT | surge | 0.0004409 | 0.0004376 | -0.75% |
| 2026-12-29T18:10 | ZECUSDT | surge | 862.1 | 839.8 | -2.59% |
| 2026-12-29T18:26 | ZAMAUSDT | surge | 0.03004 | 0.02993 | -0.37% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
