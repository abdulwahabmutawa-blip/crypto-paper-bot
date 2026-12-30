# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-30T08:00:13+00:00 · runs 8860 · equity **$437.08** (-56.29%) · cash $0.00 · open 10/10 · round trips 2915

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-566.46 · worst day $-50.94 · trades/day 25.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2492 | 48% | -0.29% | 46% | 47% | 8% |
| bottom | 423 | 47% | -0.27% | 40% | 41% | 19% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-12-30T02:05 | ZAMAUSDT | surge | TARGET | 0.5 | +2.75% | $+1.02 |
| 2026-12-30T01:18 | WIFUSDT | surge | STOP | 0.8 | -3.25% | $-1.25 |
| 2026-12-30T00:16 | GENIUSUSDT | surge | STOP | 2.5 | -3.25% | $-1.25 |
| 2026-12-30T00:16 | ZAMAUSDT | surge | TARGET | 5.8 | +2.75% | $+1.06 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-29T13:58 | BTCUSDT | bottom | 48162.8 | 48624.2 | +0.96% |
| 2026-12-29T13:58 | XRPUSDT | bottom | 0.7515 | 0.756 | +0.60% |
| 2026-12-29T17:54 | SPCXBUSDT | surge | 158.04 | 155.22 | -1.78% |
| 2026-12-29T21:03 | KORUBUSDT | bottom | 5.98 | 6.09 | +1.84% |
| 2026-12-30T05:16 | JSTUSDT | surge | 0.18622 | 0.19068 | +2.40% |
| 2026-12-30T05:16 | WIFUSDT | surge | 0.1206 | 0.1229 | +1.91% |
| 2026-12-30T07:24 | NIGHTUSDT | surge | 0.04376 | 0.04448 | +1.65% |
| 2026-12-30T07:24 | TIAUSDT | surge | 0.2448 | 0.2482 | +1.39% |
| 2026-12-30T07:42 | GIGGLEUSDT | surge | 18.29 | 18.33 | +0.22% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
