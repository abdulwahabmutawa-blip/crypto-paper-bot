# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-26T00:08:58+00:00 · runs 8504 · equity **$460.47** (-53.95%) · cash $0.00 · open 10/10 · round trips 2811

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.27%/trade · realized $-538.70 · worst day $-50.94 · trades/day 25.3

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2404 | 49% | -0.27% | 46% | 46% | 8% |
| bottom | 407 | 46% | -0.29% | 41% | 41% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-12-25T13:53 | ATUSDT | surge | TARGET | 0.0 | +2.75% | $+1.09 |
| 2026-12-25T13:53 | WLFIUSDT | surge | STOP | 22.2 | -3.25% | $-1.40 |
| 2026-12-25T13:37 | BATUSDT | surge | STOP | 1.0 | -3.25% | $-1.33 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-25T02:02 | ORDIUSDT | surge | 2.305 | 2.276 | -1.26% |
| 2026-12-25T10:58 | GIGGLEUSDT | surge | 19.76 | 19.43 | -1.67% |
| 2026-12-25T14:57 | SOXLBUSDT | bottom | 37.97 | 38.17 | +0.53% |
| 2026-12-25T15:44 | NVDABUSDT | bottom | 139.19 | 140.17 | +0.70% |
| 2026-12-25T18:32 | ONDOUSDT | bottom | 0.1573 | 0.1593 | +1.27% |
| 2026-12-25T21:32 | MAGICUSDT | surge | 0.0796 | 0.0794 | -0.25% |
| 2026-12-25T21:49 | BATUSDT | surge | 0.0715 | 0.0704 | -1.54% |
| 2026-12-25T23:17 | TIAUSDT | surge | 0.2507 | 0.2516 | +0.36% |
| 2026-12-25T23:50 | ICPUSDT | surge | 1.477 | 1.478 | +0.07% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
