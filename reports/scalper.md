# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-26T15:02:22+00:00 · runs 8560 · equity **$448.82** (-55.12%) · cash $0.00 · open 10/10 · round trips 2827

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-550.80 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2419 | 49% | -0.28% | 46% | 46% | 8% |
| bottom | 408 | 46% | -0.29% | 40% | 41% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-26T15:00 | SOXLBUSDT | bottom | TIME | 24.0 | -0.14% | $-0.06 |
| 2026-12-26T14:27 | IOUSDT | surge | STOP | 0.2 | -3.25% | $-1.31 |
| 2026-12-26T11:22 | VANAUSDT | surge | TARGET | 0.0 | +2.75% | $+1.08 |
| 2026-12-26T11:22 | MAGICUSDT | surge | TARGET | 13.5 | +2.75% | $+1.15 |
| 2026-12-26T09:58 | ORCAUSDT | surge | STOP | 0.2 | -3.25% | $-1.30 |
| 2026-12-26T09:58 | NOTUSDT | surge | STOP | 0.5 | -3.25% | $-1.30 |
| 2026-12-26T08:50 | TOWNSUSDT | surge | STOP | 0.2 | -3.25% | $-1.31 |
| 2026-12-26T07:48 | TIAUSDT | surge | STOP | 8.2 | -3.25% | $-1.34 |
| 2026-12-26T07:16 | ZKCUSDT | surge | TARGET | 0.0 | +2.75% | $+1.10 |
| 2026-12-26T05:57 | FOGOUSDT | surge | STOP | 0.0 | -3.25% | $-1.31 |
| 2026-12-26T05:25 | TOWNSUSDT | surge | STOP | 0.5 | -3.25% | $-1.33 |
| 2026-12-26T04:38 | TAOUSDT | surge | STOP | 1.5 | -3.25% | $-1.41 |
| 2026-12-26T04:38 | ICPUSDT | surge | STOP | 4.5 | -3.25% | $-1.34 |
| 2026-12-26T04:02 | BATUSDT | surge | STOP | 6.0 | -3.25% | $-1.36 |
| 2026-12-26T03:28 | GIGGLEUSDT | surge | STOP | 16.2 | -3.25% | $-1.41 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-25T15:44 | NVDABUSDT | bottom | 139.19 | 140.85 | +1.19% |
| 2026-12-25T18:32 | ONDOUSDT | bottom | 0.1573 | 0.155 | -1.46% |
| 2026-12-26T03:28 | KAVAUSDT | surge | 0.028 | 0.02787 | -0.46% |
| 2026-12-26T11:22 | CAKEUSDT | surge | 1.535 | 1.519 | -1.04% |
| 2026-12-26T11:22 | MAGICUSDT | surge | 0.0815 | 0.0803 | -1.47% |
| 2026-12-26T13:03 | TAOUSDT | surge | 176.6 | 177.6 | +0.57% |
| 2026-12-26T13:20 | CRVUSDT | surge | 0.1416 | 0.1419 | +0.21% |
| 2026-12-26T14:44 | INITUSDT | surge | 0.26748 | 0.26818 | +0.26% |
| 2026-12-26T15:00 | GUNUSDT | surge | 0.001138 | 0.001153 | +1.32% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
