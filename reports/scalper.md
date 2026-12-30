# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-30T00:48:38+00:00 · runs 8832 · equity **$430.34** (-56.97%) · cash $-0.00 · open 10/10 · round trips 2902

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-569.38 · worst day $-50.94 · trades/day 25.0

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2479 | 48% | -0.30% | 46% | 47% | 8% |
| bottom | 423 | 47% | -0.27% | 40% | 41% | 19% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-30T00:16 | GENIUSUSDT | surge | STOP | 2.5 | -3.25% | $-1.25 |
| 2026-12-30T00:16 | ZAMAUSDT | surge | TARGET | 5.8 | +2.75% | $+1.06 |
| 2026-12-29T21:35 | INTCBUSDT | surge | TIME | 24.0 | -1.86% | $-0.73 |
| 2026-12-29T21:19 | JSTUSDT | surge | TARGET | 11.2 | +2.75% | $+1.03 |
| 2026-12-29T21:03 | STRKUSDT | surge | STOP | 1.5 | -3.25% | $-1.22 |
| 2026-12-29T19:29 | BOMEUSDT | surge | STOP | 1.5 | -3.25% | $-1.26 |
| 2026-12-29T18:26 | MMTUSDT | surge | TARGET | 8.2 | +2.75% | $+1.03 |
| 2026-12-29T18:10 | HYPEUSDT | bottom | STOP | 5.2 | -3.25% | $-1.30 |
| 2026-12-29T17:54 | NBISBUSDT | surge | STOP | 0.5 | -3.25% | $-1.26 |
| 2026-12-29T17:54 | 币安人生USDT | surge | TARGET | 2.8 | +2.75% | $+1.07 |
| 2026-12-29T14:48 | FILUSDT | surge | TARGET | 2.5 | +2.75% | $+1.04 |
| 2026-12-29T13:58 | ERAUSDT | surge | STOP | 16.0 | -3.25% | $-1.28 |
| 2026-12-29T13:58 | RWUSDUSDT | bottom | TIME | 24.0 | -0.24% | $-0.09 |
| 2026-12-29T13:42 | 币安人生USDT | surge | TARGET | 2.0 | +2.75% | $+1.04 |
| 2026-12-29T12:35 | PENGUUSDT | surge | TARGET | 0.5 | +2.75% | $+1.07 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-29T02:19 | EWYBUSDT | surge | 126.63 | 125.58 | -0.83% |
| 2026-12-29T13:58 | BTCUSDT | bottom | 48162.8 | 48138.1 | -0.05% |
| 2026-12-29T13:58 | XRPUSDT | bottom | 0.7515 | 0.7509 | -0.08% |
| 2026-12-29T17:54 | SPCXBUSDT | surge | 158.04 | 154.73 | -2.09% |
| 2026-12-29T18:10 | ZECUSDT | surge | 862.1 | 869.6 | +0.87% |
| 2026-12-29T21:03 | KORUBUSDT | bottom | 5.98 | 6.03 | +0.84% |
| 2026-12-29T21:50 | BOMEUSDT | surge | 0.0004502 | 0.0004506 | +0.09% |
| 2026-12-30T00:16 | WIFUSDT | surge | 0.1189 | 0.1199 | +0.84% |
| 2026-12-30T00:16 | BMTUSDT | surge | 0.01491 | 0.01487 | -0.27% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
