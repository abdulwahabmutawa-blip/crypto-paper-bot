# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-26T04:24:03+00:00 · runs 8520 · equity **$452.40** (-54.76%) · cash $40.47 · open 9/10 · round trips 2814

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-542.13 · worst day $-50.94 · trades/day 25.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2407 | 49% | -0.28% | 46% | 46% | 8% |
| bottom | 407 | 46% | -0.29% | 41% | 41% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-26T04:02 | BATUSDT | surge | STOP | 6.0 | -3.25% | $-1.36 |
| 2026-12-26T03:28 | GIGGLEUSDT | surge | STOP | 16.2 | -3.25% | $-1.41 |
| 2026-12-26T02:21 | ORDIUSDT | surge | TIME | 24.0 | -1.51% | $-0.67 |
| 2026-12-25T22:05 | RAYUSDT | surge | TARGET | 14.2 | +2.75% | $+1.09 |
| 2026-12-25T21:49 | BATUSDT | surge | TARGET | 1.2 | +2.75% | $+1.12 |
| 2026-12-25T21:32 | ATUSDT | surge | TARGET | 0.8 | +2.75% | $+1.13 |
| 2026-12-25T20:43 | SOXSBUSDT | surge | TIME | 24.0 | +0.04% | $+0.02 |
| 2026-12-25T19:05 | HMSTRUSDT | surge | STOP | 0.5 | -3.25% | $-1.36 |
| 2026-12-25T18:48 | XRPUSDT | surge | TIME | 24.0 | +0.18% | $+0.07 |
| 2026-12-25T18:32 | XLMUSDT | surge | TIME | 24.0 | -1.67% | $-0.70 |
| 2026-12-25T18:15 | ATUSDT | surge | TARGET | 0.2 | +2.75% | $+1.12 |
| 2026-12-25T17:59 | MSTRBUSDT | surge | TIME | 24.0 | -1.32% | $-0.55 |
| 2026-12-25T15:44 | ALLOUSDT | surge | STOP | 1.8 | -3.25% | $-1.34 |
| 2026-12-25T14:57 | HOMEUSDT | surge | STOP | 0.5 | -3.25% | $-1.37 |
| 2026-12-25T14:09 | HOMEUSDT | surge | TARGET | 0.0 | +2.75% | $+1.13 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-25T14:57 | SOXLBUSDT | bottom | 37.97 | 37.78 | -0.50% |
| 2026-12-25T15:44 | NVDABUSDT | bottom | 139.19 | 139.38 | +0.14% |
| 2026-12-25T18:32 | ONDOUSDT | bottom | 0.1573 | 0.1546 | -1.72% |
| 2026-12-25T21:32 | MAGICUSDT | surge | 0.0796 | 0.0784 | -1.51% |
| 2026-12-25T23:17 | TIAUSDT | surge | 0.2507 | 0.2442 | -2.59% |
| 2026-12-25T23:50 | ICPUSDT | surge | 1.477 | 1.422 | -3.72% |
| 2026-12-26T02:55 | TAOUSDT | surge | 176.9 | 171.6 | -3.00% |
| 2026-12-26T03:28 | KAVAUSDT | surge | 0.028 | 0.02795 | -0.18% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
