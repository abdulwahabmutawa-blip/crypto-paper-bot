# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-06T09:20:19+00:00 · runs 7315 · equity **$493.35** (-50.66%) · cash $44.84 · open 9/10 · round trips 2378

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.30%/trade · realized $-507.18 · worst day $-50.94 · trades/day 25.8

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2036 | 49% | -0.29% | 46% | 47% | 7% |
| bottom | 342 | 45% | -0.37% | 40% | 43% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-06T09:00 | SAHARAUSDT | surge | STOP | 2.0 | -3.25% | $-1.41 |
| 2026-12-06T09:00 | SUSDT | surge | TARGET | 7.2 | +2.75% | $+1.24 |
| 2026-12-06T07:49 | PYTHUSDT | surge | TARGET | 6.8 | +2.75% | $+1.24 |
| 2026-12-06T07:14 | NIGHTUSDT | bottom | TARGET | 5.8 | +2.75% | $+1.24 |
| 2026-12-06T06:56 | MEGAUSDT | surge | STOP | 5.2 | -3.25% | $-1.47 |
| 2026-12-06T06:21 | PROMUSDT | surge | TARGET | 0.2 | +2.75% | $+1.16 |
| 2026-12-06T05:46 | ESPUSDT | surge | STOP | 0.8 | -3.25% | $-1.42 |
| 2026-12-06T04:52 | LINEAUSDT | surge | STOP | 5.5 | -3.25% | $-1.47 |
| 2026-12-06T03:26 | WUSDT | surge | TARGET | 2.2 | +2.75% | $+1.24 |
| 2026-12-04T18:04 | HBARUSDT | bottom | STOP | 4.0 | -3.25% | $-1.49 |
| 2026-12-04T17:13 | SUSDT | surge | STOP | 3.8 | -3.25% | $-1.48 |
| 2026-12-04T17:13 | FFUSDT | surge | STOP | 2.0 | -3.25% | $-1.48 |
| 2026-12-04T17:13 | SPCXBUSDT | bottom | STOP | 3.2 | -3.25% | $-1.47 |
| 2026-12-04T13:54 | SOXLBUSDT | bottom | TARGET | 1.5 | +2.75% | $+1.24 |
| 2026-12-04T13:54 | QNTUSDT | bottom | TARGET | 1.5 | +2.75% | $+1.24 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-05T23:08 | TRXUSDT | bottom | 0.2549 | 0.2588 | +1.53% |
| 2026-12-06T01:50 | RWUSDUSDT | bottom | 1 | 1.0001 | +0.01% |
| 2026-12-06T02:38 | APTUSDT | surge | 0.3289 | 0.3354 | +1.98% |
| 2026-12-06T03:26 | MAGICUSDT | surge | 0.0684 | 0.0674 | -1.46% |
| 2026-12-06T07:49 | RAYUSDT | surge | 1.1053 | 1.1004 | -0.44% |
| 2026-12-06T09:18 | PROMUSDT | surge | 4.469 | 4.429 | -0.90% |
| 2026-12-06T09:18 | LDOUSDT | surge | 0.1902 | 0.1904 | +0.11% |
| 2026-12-06T09:18 | ESPUSDT | surge | 0.08544 | 0.08578 | +0.40% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
