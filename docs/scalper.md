# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-26T11:07:17+00:00 · runs 8546 · equity **$450.03** (-55.00%) · cash $117.67 · open 7/10 · round trips 2823

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-551.66 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2416 | 49% | -0.28% | 46% | 46% | 8% |
| bottom | 407 | 46% | -0.29% | 41% | 41% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-12-26T02:21 | ORDIUSDT | surge | TIME | 24.0 | -1.51% | $-0.67 |
| 2026-12-25T22:05 | RAYUSDT | surge | TARGET | 14.2 | +2.75% | $+1.09 |
| 2026-12-25T21:49 | BATUSDT | surge | TARGET | 1.2 | +2.75% | $+1.12 |
| 2026-12-25T21:32 | ATUSDT | surge | TARGET | 0.8 | +2.75% | $+1.13 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-25T14:57 | SOXLBUSDT | bottom | 37.97 | 38.1 | +0.34% |
| 2026-12-25T15:44 | NVDABUSDT | bottom | 139.19 | 140.83 | +1.18% |
| 2026-12-25T18:32 | ONDOUSDT | bottom | 0.1573 | 0.1557 | -1.02% |
| 2026-12-25T21:32 | MAGICUSDT | surge | 0.0796 | 0.0818 | +2.76% |
| 2026-12-26T03:28 | KAVAUSDT | surge | 0.028 | 0.02795 | -0.18% |
| 2026-12-26T11:05 | VANAUSDT | surge | 0.651 | 0.658 | +1.08% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
