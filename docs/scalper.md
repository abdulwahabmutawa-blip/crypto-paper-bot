# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-26T13:21:38+00:00 · runs 8554 · equity **$450.06** (-54.99%) · cash $40.17 · open 9/10 · round trips 2825

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-549.44 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2418 | 49% | -0.28% | 46% | 46% | 8% |
| bottom | 407 | 46% | -0.29% | 41% | 41% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-12-26T02:21 | ORDIUSDT | surge | TIME | 24.0 | -1.51% | $-0.67 |
| 2026-12-25T22:05 | RAYUSDT | surge | TARGET | 14.2 | +2.75% | $+1.09 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-25T14:57 | SOXLBUSDT | bottom | 37.97 | 38.03 | +0.16% |
| 2026-12-25T15:44 | NVDABUSDT | bottom | 139.19 | 140.88 | +1.21% |
| 2026-12-25T18:32 | ONDOUSDT | bottom | 0.1573 | 0.1558 | -0.95% |
| 2026-12-26T03:28 | KAVAUSDT | surge | 0.028 | 0.02785 | -0.54% |
| 2026-12-26T11:22 | CAKEUSDT | surge | 1.535 | 1.527 | -0.52% |
| 2026-12-26T11:22 | MAGICUSDT | surge | 0.0815 | 0.0804 | -1.35% |
| 2026-12-26T13:03 | TAOUSDT | surge | 176.6 | 178.5 | +1.08% |
| 2026-12-26T13:20 | CRVUSDT | surge | 0.1416 | 0.1412 | -0.28% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
