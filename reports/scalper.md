# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-25T14:42:24+00:00 · runs 8471 · equity **$459.57** (-54.04%) · cash $0.00 · open 10/10 · round trips 2800

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-537.94 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2393 | 49% | -0.27% | 46% | 46% | 8% |
| bottom | 407 | 46% | -0.29% | 41% | 41% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-12-24T20:37 | NBISBUSDT | surge | TIME | 24.0 | -0.59% | $-0.24 |
| 2026-12-24T19:00 | FRAXUSDT | surge | TARGET | 0.2 | +2.75% | $+1.13 |
| 2026-12-24T18:44 | BMNRBUSDT | surge | STOP | 1.0 | -3.25% | $-1.41 |
| 2026-12-24T18:44 | INJUSDT | surge | STOP | 6.8 | -3.25% | $-1.37 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-24T17:55 | MSTRBUSDT | surge | 66.13 | 65.69 | -0.67% |
| 2026-12-24T18:28 | XLMUSDT | surge | 0.1195 | 0.1186 | -0.75% |
| 2026-12-24T18:44 | XRPUSDT | surge | 0.8102 | 0.8149 | +0.58% |
| 2026-12-24T20:37 | SOXSBUSDT | surge | 37.48 | 37.63 | +0.40% |
| 2026-12-25T02:02 | ORDIUSDT | surge | 2.305 | 2.261 | -1.91% |
| 2026-12-25T07:33 | RAYUSDT | surge | 1.3479 | 1.3624 | +1.08% |
| 2026-12-25T10:58 | GIGGLEUSDT | surge | 19.76 | 19.68 | -0.40% |
| 2026-12-25T13:53 | ALLOUSDT | surge | 0.1785 | 0.1773 | -0.67% |
| 2026-12-25T14:09 | HOMEUSDT | surge | 0.00913 | 0.00882 | -3.40% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
