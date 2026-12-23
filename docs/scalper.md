# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-23T15:08:38+00:00 · runs 8296 · equity **$462.32** (-53.77%) · cash $0.00 · open 10/10 · round trips 2764

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-537.60 · worst day $-50.94 · trades/day 25.4

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2360 | 49% | -0.28% | 46% | 46% | 8% |
| bottom | 404 | 46% | -0.30% | 41% | 42% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-12-23T07:57 | ALLOUSDT | surge | TARGET | 0.5 | +2.75% | $+1.13 |
| 2026-12-23T07:57 | CHZUSDT | surge | STOP | 3.0 | -3.25% | $-1.33 |
| 2026-12-23T07:41 | KAITOUSDT | surge | TARGET | 0.2 | +2.75% | $+1.13 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-22T21:44 | SHIBUSDT | surge | 3.23e-06 | 3.16e-06 | -2.17% |
| 2026-12-23T06:51 | RWUSDUSDT | bottom | 0.9996 | 0.9997 | +0.01% |
| 2026-12-23T07:57 | LAYERUSDT | bottom | 0.0342 | 0.0339 | -0.88% |
| 2026-12-23T08:31 | FORMUSDT | surge | 0.1244 | 0.1276 | +2.57% |
| 2026-12-23T11:40 | PEPEUSDT | bottom | 3.86e-06 | 3.84e-06 | -0.52% |
| 2026-12-23T12:49 | ASTERUSDT | surge | 0.4062 | 0.4068 | +0.15% |
| 2026-12-23T13:58 | PROMUSDT | surge | 3.829 | 3.819 | -0.26% |
| 2026-12-23T14:49 | 币安人生USDT | surge | 0.5479 | 0.5484 | +0.09% |
| 2026-12-23T15:06 | SPCXBUSDT | surge | 157.53 | 159.01 | +0.94% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
