# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-30T07:26:32+00:00 · runs 8858 · equity **$435.29** (-56.47%) · cash $0.00 · open 10/10 · round trips 2914

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-565.20 · worst day $-50.94 · trades/day 25.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2491 | 48% | -0.29% | 46% | 47% | 8% |
| bottom | 423 | 47% | -0.27% | 40% | 41% | 19% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-12-30T02:05 | ZAMAUSDT | surge | TARGET | 0.5 | +2.75% | $+1.02 |
| 2026-12-30T01:18 | WIFUSDT | surge | STOP | 0.8 | -3.25% | $-1.25 |
| 2026-12-30T00:16 | GENIUSUSDT | surge | STOP | 2.5 | -3.25% | $-1.25 |
| 2026-12-30T00:16 | ZAMAUSDT | surge | TARGET | 5.8 | +2.75% | $+1.06 |
| 2026-12-29T21:35 | INTCBUSDT | surge | TIME | 24.0 | -1.86% | $-0.73 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-29T13:58 | BTCUSDT | bottom | 48162.8 | 48566.7 | +0.84% |
| 2026-12-29T13:58 | XRPUSDT | bottom | 0.7515 | 0.755 | +0.47% |
| 2026-12-29T17:54 | SPCXBUSDT | surge | 158.04 | 155.33 | -1.71% |
| 2026-12-29T21:03 | KORUBUSDT | bottom | 5.98 | 6.1 | +2.01% |
| 2026-12-30T05:16 | 币安人生USDT | surge | 0.6178 | 0.6005 | -2.80% |
| 2026-12-30T05:16 | JSTUSDT | surge | 0.18622 | 0.18967 | +1.85% |
| 2026-12-30T05:16 | WIFUSDT | surge | 0.1206 | 0.1205 | -0.08% |
| 2026-12-30T07:24 | NIGHTUSDT | surge | 0.04376 | 0.04402 | +0.59% |
| 2026-12-30T07:24 | TIAUSDT | surge | 0.2448 | 0.2453 | +0.20% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
