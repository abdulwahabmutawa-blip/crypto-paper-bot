# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-30T06:53:56+00:00 · runs 8856 · equity **$434.51** (-56.55%) · cash $0.00 · open 10/10 · round trips 2912

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-567.36 · worst day $-50.94 · trades/day 25.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2489 | 48% | -0.29% | 46% | 47% | 8% |
| bottom | 423 | 47% | -0.27% | 40% | 41% | 19% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-30T05:33 | BOMEUSDT | surge | TARGET | 7.5 | +2.75% | $+1.06 |
| 2026-12-30T05:16 | SAGAUSDT | surge | TARGET | 0.0 | +2.75% | $+1.01 |
| 2026-12-30T05:16 | HAEDALUSDT | surge | TARGET | 0.0 | +2.75% | $+1.01 |
| 2026-12-30T05:16 | BMTUSDT | surge | TARGET | 4.8 | +2.75% | $+1.06 |
| 2026-12-30T05:16 | ZECUSDT | surge | TARGET | 11.0 | +2.75% | $+1.07 |
| 2026-12-30T05:13 | TAOUSDT | surge | STOP | 1.8 | -3.25% | $-1.23 |
| 2026-12-30T03:55 | ZAMAUSDT | surge | STOP | 0.8 | -3.25% | $-1.23 |
| 2026-12-30T02:36 | EWYBUSDT | surge | TIME | 24.0 | -1.30% | $-0.49 |
| 2026-12-30T02:05 | ZAMAUSDT | surge | TARGET | 0.5 | +2.75% | $+1.02 |
| 2026-12-30T01:18 | WIFUSDT | surge | STOP | 0.8 | -3.25% | $-1.25 |
| 2026-12-30T00:16 | GENIUSUSDT | surge | STOP | 2.5 | -3.25% | $-1.25 |
| 2026-12-30T00:16 | ZAMAUSDT | surge | TARGET | 5.8 | +2.75% | $+1.06 |
| 2026-12-29T21:35 | INTCBUSDT | surge | TIME | 24.0 | -1.86% | $-0.73 |
| 2026-12-29T21:19 | JSTUSDT | surge | TARGET | 11.2 | +2.75% | $+1.03 |
| 2026-12-29T21:03 | STRKUSDT | surge | STOP | 1.5 | -3.25% | $-1.22 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-29T13:58 | BTCUSDT | bottom | 48162.8 | 48655.3 | +1.02% |
| 2026-12-29T13:58 | XRPUSDT | bottom | 0.7515 | 0.7544 | +0.39% |
| 2026-12-29T17:54 | SPCXBUSDT | surge | 158.04 | 155.24 | -1.77% |
| 2026-12-29T21:03 | KORUBUSDT | bottom | 5.98 | 6.07 | +1.51% |
| 2026-12-30T05:16 | 币安人生USDT | surge | 0.6178 | 0.6186 | +0.13% |
| 2026-12-30T05:16 | JSTUSDT | surge | 0.18622 | 0.18919 | +1.59% |
| 2026-12-30T05:16 | WIFUSDT | surge | 0.1206 | 0.1201 | -0.41% |
| 2026-12-30T05:16 | NIGHTUSDT | surge | 0.04266 | 0.04355 | +2.09% |
| 2026-12-30T05:33 | CHIPUSDT | surge | 0.02108 | 0.02116 | +0.38% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
