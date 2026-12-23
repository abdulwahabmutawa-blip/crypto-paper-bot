# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-23T19:13:55+00:00 · runs 8309 · equity **$461.33** (-53.87%) · cash $0.00 · open 10/10 · round trips 2767

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-536.77 · worst day $-50.94 · trades/day 25.4

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2363 | 49% | -0.27% | 46% | 46% | 8% |
| bottom | 404 | 46% | -0.30% | 41% | 42% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-23T18:09 | CUSDT | surge | TARGET | 2.5 | +2.75% | $+1.14 |
| 2026-12-23T15:41 | SHIBUSDT | surge | STOP | 17.8 | -3.25% | $-1.42 |
| 2026-12-23T15:24 | FORMUSDT | surge | TARGET | 6.5 | +2.75% | $+1.11 |
| 2026-12-23T15:06 | MINIMAXBUSDT | surge | TARGET | 4.5 | +2.75% | $+1.17 |
| 2026-12-23T14:49 | BNCBUSDT | surge | TARGET | 14.8 | +2.75% | $+1.15 |
| 2026-12-23T13:58 | MUBARAKUSDT | surge | STOP | 5.2 | -3.25% | $-1.32 |
| 2026-12-23T12:49 | JTOUSDT | surge | TARGET | 1.2 | +2.75% | $+1.08 |
| 2026-12-23T11:40 | ASTERUSDT | surge | TIME | 24.0 | +0.53% | $+0.22 |
| 2026-12-23T11:23 | BANKUSDT | bottom | STOP | 2.5 | -3.25% | $-1.32 |
| 2026-12-23T10:28 | WLFIUSDT | surge | TARGET | 2.2 | +2.75% | $+1.14 |
| 2026-12-23T08:31 | MIRAUSDT | bottom | TARGET | 0.2 | +2.75% | $+1.10 |
| 2026-12-23T08:14 | KAITOUSDT | surge | STOP | 0.2 | -3.25% | $-1.35 |
| 2026-12-23T08:14 | PROMUSDT | surge | STOP | 3.2 | -3.25% | $-1.33 |
| 2026-12-23T08:14 | MUBUSDT | bottom | TIME | 24.0 | +0.55% | $+0.22 |
| 2026-12-23T07:57 | KAITOUSDT | surge | TARGET | 0.0 | +2.75% | $+1.16 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-23T06:51 | RWUSDUSDT | bottom | 0.9996 | 0.9998 | +0.02% |
| 2026-12-23T07:57 | LAYERUSDT | bottom | 0.0342 | 0.0337 | -1.46% |
| 2026-12-23T11:40 | PEPEUSDT | bottom | 3.86e-06 | 3.89e-06 | +0.78% |
| 2026-12-23T12:49 | ASTERUSDT | surge | 0.4062 | 0.4024 | -0.94% |
| 2026-12-23T13:58 | PROMUSDT | surge | 3.829 | 3.857 | +0.73% |
| 2026-12-23T14:49 | 币安人生USDT | surge | 0.5479 | 0.5412 | -1.22% |
| 2026-12-23T15:06 | SPCXBUSDT | surge | 157.53 | 156.49 | -0.66% |
| 2026-12-23T15:41 | MINIMAXBUSDT | surge | 32.04 | 31.93 | -0.34% |
| 2026-12-23T18:09 | ZILUSDT | surge | 0.000969 | 0.000956 | -1.34% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
