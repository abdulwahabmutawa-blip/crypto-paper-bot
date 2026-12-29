# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-29T12:20:56+00:00 · runs 8793 · equity **$431.67** (-56.83%) · cash $0.00 · open 10/10 · round trips 2887

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-568.33 · worst day $-50.94 · trades/day 25.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2466 | 48% | -0.30% | 46% | 47% | 8% |
| bottom | 421 | 47% | -0.26% | 40% | 41% | 19% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-29T12:02 | MEMEUSDT | surge | STOP | 0.0 | -3.25% | $-1.27 |
| 2026-12-29T11:46 | MEMEUSDT | surge | TARGET | 0.5 | +2.75% | $+1.03 |
| 2026-12-29T11:46 | PENGUUSDT | surge | TARGET | 1.2 | +2.75% | $+1.06 |
| 2026-12-29T11:29 | SFPUSDT | surge | STOP | 13.8 | -3.25% | $-1.28 |
| 2026-12-29T11:13 | UNIUSDT | surge | STOP | 5.5 | -3.25% | $-1.25 |
| 2026-12-29T10:23 | MEMEUSDT | surge | TARGET | 0.2 | +2.75% | $+1.03 |
| 2026-12-29T09:49 | WLDUSDT | surge | STOP | 2.5 | -3.25% | $-1.25 |
| 2026-12-29T09:49 | PENDLEUSDT | surge | STOP | 4.5 | -3.25% | $-1.26 |
| 2026-12-29T09:49 | MONUSDT | surge | STOP | 11.5 | -3.25% | $-1.28 |
| 2026-12-29T05:23 | MSTRBUSDT | bottom | TIME | 24.0 | +2.05% | $+0.79 |
| 2026-12-29T05:23 | SKYUSDT | surge | TIME | 24.0 | -1.05% | $-0.41 |
| 2026-12-29T03:43 | EULUSDT | bottom | TIME | 24.0 | +0.34% | $+0.13 |
| 2026-12-29T02:19 | PREDICTUSDT | surge | STOP | 4.2 | -3.25% | $-1.28 |
| 2026-12-28T18:55 | BARDUSDT | surge | TARGET | 4.8 | +2.75% | $+1.07 |
| 2026-12-28T07:41 | SOXSBUSDT | surge | TARGET | 5.2 | +2.75% | $+1.07 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-28T13:39 | RWUSDUSDT | bottom | 0.9996 | 0.9994 | -0.02% |
| 2026-12-28T21:17 | INTCBUSDT | surge | 58.41 | 57.47 | -1.61% |
| 2026-12-28T21:33 | ERAUSDT | surge | 0.049 | 0.0477 | -2.65% |
| 2026-12-29T02:19 | EWYBUSDT | surge | 126.63 | 126.63 | +0.00% |
| 2026-12-29T09:49 | MMTUSDT | surge | 0.1457 | 0.1493 | +2.47% |
| 2026-12-29T09:49 | JSTUSDT | surge | 0.17762 | 0.17827 | +0.37% |
| 2026-12-29T11:29 | 币安人生USDT | surge | 0.5572 | 0.5589 | +0.31% |
| 2026-12-29T11:46 | PENGUUSDT | surge | 0.003373 | 0.003412 | +1.16% |
| 2026-12-29T12:02 | FILUSDT | surge | 0.4357 | 0.4363 | +0.14% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
