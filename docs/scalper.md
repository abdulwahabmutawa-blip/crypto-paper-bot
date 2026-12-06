# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-06T10:13:39+00:00 · runs 7318 · equity **$495.71** (-50.43%) · cash $0.00 · open 10/10 · round trips 2380

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.30%/trade · realized $-507.40 · worst day $-50.94 · trades/day 25.9

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2038 | 49% | -0.29% | 46% | 47% | 7% |
| bottom | 342 | 45% | -0.37% | 40% | 43% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-06T10:11 | PROMUSDT | surge | STOP | 0.5 | -3.25% | $-1.46 |
| 2026-12-06T09:35 | APTUSDT | surge | TARGET | 6.8 | +2.75% | $+1.24 |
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

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-05T23:08 | TRXUSDT | bottom | 0.2549 | 0.2591 | +1.65% |
| 2026-12-06T01:50 | RWUSDUSDT | bottom | 1 | 1 | +0.00% |
| 2026-12-06T03:26 | MAGICUSDT | surge | 0.0684 | 0.067 | -2.05% |
| 2026-12-06T07:49 | RAYUSDT | surge | 1.1053 | 1.108 | +0.24% |
| 2026-12-06T09:18 | LDOUSDT | surge | 0.1902 | 0.1923 | +1.10% |
| 2026-12-06T09:18 | ESPUSDT | surge | 0.08544 | 0.08728 | +2.15% |
| 2026-12-06T09:53 | ENSUSDT | surge | 2.79 | 2.8 | +0.36% |
| 2026-12-06T10:11 | POLYXUSDT | surge | 0.02115 | 0.02199 | +3.97% |
| 2026-12-06T10:11 | PHAUSDT | surge | 0.0234 | 0.0233 | -0.43% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
