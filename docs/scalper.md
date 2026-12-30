# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-30T16:06:08+00:00 · runs 8889 · equity **$445.89** (-55.41%) · cash $0.00 · open 10/10 · round trips 2931

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.27%/trade · realized $-552.71 · worst day $-50.94 · trades/day 25.3

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2506 | 49% | -0.28% | 46% | 46% | 8% |
| bottom | 425 | 47% | -0.27% | 40% | 40% | 20% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-30T16:04 | WLFIUSDT | surge | TARGET | 0.0 | +2.75% | $+1.12 |
| 2026-12-30T15:47 | WLFIUSDT | surge | TARGET | 1.0 | +2.75% | $+1.17 |
| 2026-12-30T15:47 | SPCXBUSDT | surge | STOP | 21.8 | -3.25% | $-1.26 |
| 2026-12-30T14:41 | ZENUSDT | surge | TARGET | 0.0 | +2.75% | $+1.15 |
| 2026-12-30T14:41 | XPLUSDT | surge | TARGET | 1.2 | +2.75% | $+1.14 |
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

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-29T21:03 | KORUBUSDT | bottom | 5.98 | 5.91 | -1.17% |
| 2026-12-30T07:24 | TIAUSDT | surge | 0.2448 | 0.2456 | +0.33% |
| 2026-12-30T07:42 | GIGGLEUSDT | surge | 18.29 | 18.2 | -0.49% |
| 2026-12-30T13:01 | LINEAUSDT | surge | 0.001722 | 0.001752 | +1.74% |
| 2026-12-30T14:07 | OPUSDT | surge | 0.0649 | 0.0652 | +0.46% |
| 2026-12-30T14:24 | ARUSDT | surge | 2.174 | 2.157 | -0.78% |
| 2026-12-30T14:41 | XPLUSDT | surge | 0.02593 | 0.02551 | -1.62% |
| 2026-12-30T15:47 | MAVUSDT | surge | 0.00603 | 0.00591 | -1.99% |
| 2026-12-30T16:04 | UNIUSDT | surge | 4.838 | 4.838 | +0.00% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
