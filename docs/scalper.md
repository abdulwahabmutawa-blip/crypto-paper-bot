# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-30T14:25:54+00:00 · runs 8883 · equity **$447.79** (-55.22%) · cash $0.00 · open 10/10 · round trips 2926

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-556.03 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2501 | 49% | -0.28% | 46% | 46% | 8% |
| bottom | 425 | 47% | -0.27% | 40% | 40% | 20% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-30T14:24 | BIOUSDT | surge | TARGET | 0.0 | +2.75% | $+1.07 |
| 2026-12-30T14:24 | WLFIUSDT | surge | TARGET | 0.8 | +2.75% | $+1.17 |
| 2026-12-30T14:07 | XRPUSDT | bottom | TIME | 24.0 | +0.26% | $+0.10 |
| 2026-12-30T14:07 | BTCUSDT | bottom | TIME | 24.0 | +1.10% | $+0.42 |
| 2026-12-30T13:17 | CHIPUSDT | surge | TARGET | 4.2 | +2.75% | $+1.14 |
| 2026-12-30T13:01 | WLFIUSDT | surge | TARGET | 0.2 | +2.75% | $+1.11 |
| 2026-12-30T13:01 | SOMIUSDT | surge | TARGET | 0.0 | +2.75% | $+1.11 |
| 2026-12-30T12:44 | WLFIUSDT | surge | TARGET | 4.0 | +2.75% | $+1.09 |
| 2026-12-30T12:44 | WIFUSDT | surge | TARGET | 7.2 | +2.75% | $+1.06 |
| 2026-12-30T08:47 | NIGHTUSDT | surge | TARGET | 1.2 | +2.75% | $+1.11 |
| 2026-12-30T08:15 | JSTUSDT | surge | TARGET | 2.8 | +2.75% | $+1.06 |
| 2026-12-30T07:42 | 币安人生USDT | surge | STOP | 2.0 | -3.25% | $-1.26 |
| 2026-12-30T07:24 | CHIPUSDT | surge | TARGET | 1.5 | +2.75% | $+1.09 |
| 2026-12-30T07:24 | NIGHTUSDT | surge | TARGET | 1.8 | +2.75% | $+1.06 |
| 2026-12-30T05:33 | BOMEUSDT | surge | TARGET | 7.5 | +2.75% | $+1.06 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-29T17:54 | SPCXBUSDT | surge | 158.04 | 154.96 | -1.95% |
| 2026-12-29T21:03 | KORUBUSDT | bottom | 5.98 | 6.11 | +2.17% |
| 2026-12-30T07:24 | TIAUSDT | surge | 0.2448 | 0.2484 | +1.47% |
| 2026-12-30T07:42 | GIGGLEUSDT | surge | 18.29 | 18.17 | -0.66% |
| 2026-12-30T13:01 | XPLUSDT | surge | 0.02532 | 0.02587 | +2.17% |
| 2026-12-30T13:01 | LINEAUSDT | surge | 0.001722 | 0.001737 | +0.87% |
| 2026-12-30T14:07 | OPUSDT | surge | 0.0649 | 0.0654 | +0.77% |
| 2026-12-30T14:24 | ARUSDT | surge | 2.174 | 2.204 | +1.38% |
| 2026-12-30T14:24 | ZENUSDT | surge | 3.567 | 3.678 | +3.11% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
