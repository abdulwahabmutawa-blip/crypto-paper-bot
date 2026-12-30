# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-30T12:46:16+00:00 · runs 8877 · equity **$439.76** (-56.02%) · cash $0.00 · open 10/10 · round trips 2919

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-562.13 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2496 | 49% | -0.29% | 46% | 46% | 8% |
| bottom | 423 | 47% | -0.27% | 40% | 41% | 19% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-30T12:44 | WLFIUSDT | surge | TARGET | 4.0 | +2.75% | $+1.09 |
| 2026-12-30T12:44 | WIFUSDT | surge | TARGET | 7.2 | +2.75% | $+1.06 |
| 2026-12-30T08:47 | NIGHTUSDT | surge | TARGET | 1.2 | +2.75% | $+1.11 |
| 2026-12-30T08:15 | JSTUSDT | surge | TARGET | 2.8 | +2.75% | $+1.06 |
| 2026-12-30T07:42 | 币安人生USDT | surge | STOP | 2.0 | -3.25% | $-1.26 |
| 2026-12-30T07:24 | CHIPUSDT | surge | TARGET | 1.5 | +2.75% | $+1.09 |
| 2026-12-30T07:24 | NIGHTUSDT | surge | TARGET | 1.8 | +2.75% | $+1.06 |
| 2026-12-30T05:33 | BOMEUSDT | surge | TARGET | 7.5 | +2.75% | $+1.06 |
| 2026-12-30T05:16 | SAGAUSDT | surge | TARGET | 0.0 | +2.75% | $+1.01 |
| 2026-12-30T05:16 | HAEDALUSDT | surge | TARGET | 0.0 | +2.75% | $+1.01 |
| 2026-12-30T05:16 | BMTUSDT | surge | TARGET | 4.8 | +2.75% | $+1.06 |
| 2026-12-30T05:16 | ZECUSDT | surge | TARGET | 11.0 | +2.75% | $+1.07 |
| 2026-12-30T05:13 | TAOUSDT | surge | STOP | 1.8 | -3.25% | $-1.23 |
| 2026-12-30T03:55 | ZAMAUSDT | surge | STOP | 0.8 | -3.25% | $-1.23 |
| 2026-12-30T02:36 | EWYBUSDT | surge | TIME | 24.0 | -1.30% | $-0.49 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-29T13:58 | BTCUSDT | bottom | 48162.8 | 48698.8 | +1.11% |
| 2026-12-29T13:58 | XRPUSDT | bottom | 0.7515 | 0.7563 | +0.64% |
| 2026-12-29T17:54 | SPCXBUSDT | surge | 158.04 | 155.45 | -1.64% |
| 2026-12-29T21:03 | KORUBUSDT | bottom | 5.98 | 6.14 | +2.68% |
| 2026-12-30T07:24 | TIAUSDT | surge | 0.2448 | 0.2479 | +1.27% |
| 2026-12-30T07:42 | GIGGLEUSDT | surge | 18.29 | 18.24 | -0.27% |
| 2026-12-30T08:47 | CHIPUSDT | surge | 0.02141 | 0.0212 | -0.98% |
| 2026-12-30T12:44 | SOMIUSDT | surge | 0.1743 | 0.1781 | +2.18% |
| 2026-12-30T12:44 | WLFIUSDT | surge | 0.0064 | 0.0064 | +0.00% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
