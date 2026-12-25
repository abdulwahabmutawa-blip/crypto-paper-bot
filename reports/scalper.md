# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-25T18:17:16+00:00 · runs 8482 · equity **$457.41** (-54.26%) · cash $0.00 · open 10/10 · round trips 2804

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-540.08 · worst day $-50.94 · trades/day 25.3

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2397 | 49% | -0.28% | 46% | 46% | 8% |
| bottom | 407 | 46% | -0.29% | 41% | 41% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-25T18:15 | ATUSDT | surge | TARGET | 0.2 | +2.75% | $+1.12 |
| 2026-12-25T17:59 | MSTRBUSDT | surge | TIME | 24.0 | -1.32% | $-0.55 |
| 2026-12-25T15:44 | ALLOUSDT | surge | STOP | 1.8 | -3.25% | $-1.34 |
| 2026-12-25T14:57 | HOMEUSDT | surge | STOP | 0.5 | -3.25% | $-1.37 |
| 2026-12-25T14:09 | HOMEUSDT | surge | TARGET | 0.0 | +2.75% | $+1.13 |
| 2026-12-25T13:53 | ATUSDT | surge | TARGET | 0.0 | +2.75% | $+1.09 |
| 2026-12-25T13:53 | WLFIUSDT | surge | STOP | 22.2 | -3.25% | $-1.40 |
| 2026-12-25T13:37 | BATUSDT | surge | STOP | 1.0 | -3.25% | $-1.33 |
| 2026-12-25T12:18 | NIGHTUSDT | surge | TARGET | 5.5 | +2.75% | $+1.10 |
| 2026-12-25T10:58 | COINBUSDT | surge | TARGET | 22.8 | +2.75% | $+1.16 |
| 2026-12-25T07:33 | PUMPUSDT | surge | STOP | 5.8 | -3.25% | $-1.33 |
| 2026-12-25T06:42 | STRKUSDT | surge | STOP | 11.8 | -3.25% | $-1.34 |
| 2026-12-25T02:02 | CATIUSDT | surge | TARGET | 4.0 | +2.75% | $+1.18 |
| 2026-12-25T01:30 | FRAXUSDT | surge | STOP | 6.2 | -3.25% | $-1.38 |
| 2026-12-24T21:58 | DRAMBUSDT | surge | TIME | 24.0 | -2.23% | $-0.98 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-24T18:28 | XLMUSDT | surge | 0.1195 | 0.1176 | -1.59% |
| 2026-12-24T18:44 | XRPUSDT | surge | 0.8102 | 0.8117 | +0.19% |
| 2026-12-24T20:37 | SOXSBUSDT | surge | 37.48 | 37.47 | -0.03% |
| 2026-12-25T02:02 | ORDIUSDT | surge | 2.305 | 2.251 | -2.34% |
| 2026-12-25T07:33 | RAYUSDT | surge | 1.3479 | 1.3352 | -0.94% |
| 2026-12-25T10:58 | GIGGLEUSDT | surge | 19.76 | 19.62 | -0.71% |
| 2026-12-25T14:57 | SOXLBUSDT | bottom | 37.97 | 38.18 | +0.55% |
| 2026-12-25T15:44 | NVDABUSDT | bottom | 139.19 | 139.88 | +0.50% |
| 2026-12-25T18:15 | HMSTRUSDT | surge | 0.0001073 | 0.0001057 | -1.49% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
