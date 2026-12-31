# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-31T14:27:25+00:00 · runs 8949 · equity **$439.23** (-56.08%) · cash $0.00 · open 10/10 · round trips 2953

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-557.94 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2526 | 49% | -0.28% | 46% | 46% | 8% |
| bottom | 427 | 47% | -0.27% | 40% | 41% | 19% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-31T11:07 | BANANAS31USDT | surge | STOP | 2.0 | -3.25% | $-1.31 |
| 2026-12-31T08:45 | PHAUSDT | surge | TARGET | 1.2 | +2.75% | $+1.08 |
| 2026-12-31T08:28 | WLFIUSDT | surge | STOP | 5.8 | -3.25% | $-1.32 |
| 2026-12-31T07:53 | GIGGLEUSDT | surge | TIME | 24.0 | +1.66% | $+0.62 |
| 2026-12-31T07:18 | PORTALUSDT | surge | STOP | 5.8 | -3.25% | $-1.32 |
| 2026-12-31T07:01 | PEPEUSDT | surge | STOP | 6.0 | -3.25% | $-1.32 |
| 2026-12-31T03:01 | EIGENUSDT | surge | TARGET | 3.5 | +2.75% | $+1.08 |
| 2026-12-31T02:28 | EDENUSDT | bottom | TARGET | 3.2 | +2.75% | $+1.08 |
| 2026-12-31T01:23 | PORTALUSDT | surge | TARGET | 1.8 | +2.75% | $+1.08 |
| 2026-12-31T01:06 | POLUSDT | surge | TARGET | 1.8 | +2.75% | $+1.08 |
| 2026-12-31T00:50 | MSTRBUSDT | surge | TARGET | 1.2 | +2.75% | $+1.08 |
| 2026-12-31T00:33 | MUBARAKUSDT | surge | TARGET | 1.2 | +2.75% | $+1.08 |
| 2026-12-30T23:11 | WLFIUSDT | surge | STOP | 4.5 | -3.25% | $-1.28 |
| 2026-12-30T23:11 | DASHUSDT | surge | TARGET | 6.5 | +2.75% | $+1.14 |
| 2026-12-30T23:11 | UNIUSDT | surge | STOP | 2.0 | -3.25% | $-1.36 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-30T23:11 | SNDKBUSDT | bottom | 85.59 | 84.77 | -0.96% |
| 2026-12-30T23:11 | NVDABUSDT | bottom | 136.25 | 135.14 | -0.81% |
| 2026-12-31T00:33 | BMNRBUSDT | surge | 13.15 | 13.25 | +0.76% |
| 2026-12-31T01:06 | AVAXUSDT | surge | 5.786 | 5.687 | -1.71% |
| 2026-12-31T03:01 | MUBARAKUSDT | surge | 0.02792 | 0.02762 | -1.07% |
| 2026-12-31T07:01 | ZKUSDT | surge | 0.00677 | 0.00678 | +0.15% |
| 2026-12-31T07:53 | SEIUSDT | surge | 0.03107 | 0.03067 | -1.29% |
| 2026-12-31T08:28 | ATOMUSDT | surge | 1.002 | 0.984 | -1.80% |
| 2026-12-31T11:07 | WINUSDT | surge | 8.177e-05 | 8.141e-05 | -0.44% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
