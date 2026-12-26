# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-26T03:13:18+00:00 · runs 8515 · equity **$457.30** (-54.27%) · cash $0.00 · open 10/10 · round trips 2812

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-539.36 · worst day $-50.94 · trades/day 25.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2405 | 49% | -0.27% | 46% | 46% | 8% |
| bottom | 407 | 46% | -0.29% | 41% | 41% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-12-25T13:53 | ATUSDT | surge | TARGET | 0.0 | +2.75% | $+1.09 |
| 2026-12-25T13:53 | WLFIUSDT | surge | STOP | 22.2 | -3.25% | $-1.40 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-25T10:58 | GIGGLEUSDT | surge | 19.76 | 19.18 | -2.94% |
| 2026-12-25T14:57 | SOXLBUSDT | bottom | 37.97 | 37.92 | -0.13% |
| 2026-12-25T15:44 | NVDABUSDT | bottom | 139.19 | 139.85 | +0.47% |
| 2026-12-25T18:32 | ONDOUSDT | bottom | 0.1573 | 0.1572 | -0.06% |
| 2026-12-25T21:32 | MAGICUSDT | surge | 0.0796 | 0.079 | -0.75% |
| 2026-12-25T21:49 | BATUSDT | surge | 0.0715 | 0.0707 | -1.12% |
| 2026-12-25T23:17 | TIAUSDT | surge | 0.2507 | 0.2485 | -0.88% |
| 2026-12-25T23:50 | ICPUSDT | surge | 1.477 | 1.457 | -1.35% |
| 2026-12-26T02:55 | TAOUSDT | surge | 176.9 | 175 | -1.07% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
