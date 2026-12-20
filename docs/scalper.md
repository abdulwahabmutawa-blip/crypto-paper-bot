# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-20T10:58:28+00:00 · runs 8022 · equity **$467.78** (-53.22%) · cash $0.00 · open 10/10 · round trips 2664

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-530.47 · worst day $-50.94 · trades/day 25.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2273 | 49% | -0.28% | 46% | 46% | 8% |
| bottom | 391 | 46% | -0.30% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-20T10:57 | ALGOUSDT | surge | TARGET | 2.2 | +2.75% | $+1.18 |
| 2026-12-20T09:54 | WLFIUSDT | bottom | TARGET | 5.0 | +2.75% | $+1.20 |
| 2026-12-20T09:39 | MORPHOUSDT | surge | TARGET | 16.0 | +2.75% | $+1.09 |
| 2026-12-20T08:20 | NOTUSDT | surge | STOP | 2.0 | -3.25% | $-1.44 |
| 2026-12-20T05:38 | XPLUSDT | surge | STOP | 6.2 | -3.25% | $-1.49 |
| 2026-12-20T04:32 | EGLDUSDT | surge | TARGET | 1.8 | +2.75% | $+1.21 |
| 2026-12-20T04:32 | BARDUSDT | surge | STOP | 1.8 | -3.25% | $-1.43 |
| 2026-12-20T04:32 | SHELLUSDT | surge | STOP | 6.2 | -3.25% | $-1.45 |
| 2026-12-20T03:27 | PENDLEUSDT | surge | STOP | 5.8 | -3.25% | $-1.32 |
| 2026-12-20T02:38 | VETUSDT | surge | STOP | 0.5 | -3.25% | $-1.50 |
| 2026-12-20T02:38 | PYTHUSDT | surge | STOP | 4.2 | -3.25% | $-1.45 |
| 2026-12-20T01:49 | VETUSDT | surge | TARGET | 0.5 | +2.75% | $+1.23 |
| 2026-12-20T01:00 | BARDUSDT | surge | TARGET | 0.0 | +2.75% | $+1.24 |
| 2026-12-20T01:00 | SPCXBUSDT | surge | TIME | 24.0 | +0.83% | $+0.36 |
| 2026-12-20T00:43 | VETUSDT | surge | TARGET | 7.5 | +2.75% | $+1.20 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-19T22:44 | QNTUSDT | surge | 124.32 | 122.59 | -1.39% |
| 2026-12-20T00:23 | INJUSDT | surge | 5.151 | 5.067 | -1.63% |
| 2026-12-20T01:00 | LDOUSDT | surge | 0.2265 | 0.2229 | -1.59% |
| 2026-12-20T03:27 | TRXUSDT | bottom | 0.2816 | 0.2817 | +0.04% |
| 2026-12-20T04:32 | ARBUSDT | surge | 0.113 | 0.1126 | -0.35% |
| 2026-12-20T04:32 | LTCUSDT | bottom | 42.37 | 42.84 | +1.11% |
| 2026-12-20T09:54 | BEAMXUSDT | surge | 0.00363 | 0.003594 | -0.99% |
| 2026-12-20T09:54 | CKBUSDT | surge | 0.001461 | 0.001509 | +3.29% |
| 2026-12-20T10:57 | 0GUSDT | surge | 0.0782 | 0.0762 | -2.56% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
