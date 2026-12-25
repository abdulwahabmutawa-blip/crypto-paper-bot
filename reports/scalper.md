# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-25T04:45:47+00:00 · runs 8434 · equity **$461.15** (-53.89%) · cash $0.00 · open 10/10 · round trips 2792

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-537.03 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2385 | 49% | -0.27% | 46% | 46% | 8% |
| bottom | 407 | 46% | -0.29% | 41% | 41% | 18% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-25T02:02 | CATIUSDT | surge | TARGET | 4.0 | +2.75% | $+1.18 |
| 2026-12-25T01:30 | FRAXUSDT | surge | STOP | 6.2 | -3.25% | $-1.38 |
| 2026-12-24T21:58 | DRAMBUSDT | surge | TIME | 24.0 | -2.23% | $-0.98 |
| 2026-12-24T20:37 | NBISBUSDT | surge | TIME | 24.0 | -0.59% | $-0.24 |
| 2026-12-24T19:00 | FRAXUSDT | surge | TARGET | 0.2 | +2.75% | $+1.13 |
| 2026-12-24T18:44 | BMNRBUSDT | surge | STOP | 1.0 | -3.25% | $-1.41 |
| 2026-12-24T18:44 | INJUSDT | surge | STOP | 6.8 | -3.25% | $-1.37 |
| 2026-12-24T18:44 | ARBUSDT | surge | STOP | 10.5 | -3.25% | $-1.37 |
| 2026-12-24T18:28 | CRVUSDT | surge | STOP | 2.8 | -3.25% | $-1.40 |
| 2026-12-24T17:55 | PROMUSDT | surge | TARGET | 4.5 | +2.75% | $+1.10 |
| 2026-12-24T17:23 | BEAMXUSDT | surge | STOP | 8.5 | -3.25% | $-1.45 |
| 2026-12-24T15:18 | PLUMEUSDT | surge | TARGET | 2.8 | +2.75% | $+1.14 |
| 2026-12-24T15:18 | SPCXBUSDT | surge | TIME | 24.0 | -0.98% | $-0.43 |
| 2026-12-24T13:02 | ASTERUSDT | surge | TIME | 24.0 | -0.37% | $-0.15 |
| 2026-12-24T12:28 | SENTUSDT | surge | TARGET | 3.0 | +2.75% | $+1.11 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-24T11:54 | COINBUSDT | surge | 100.99 | 102.01 | +1.01% |
| 2026-12-24T15:18 | WLFIUSDT | surge | 0.007 | 0.0069 | -1.43% |
| 2026-12-24T17:55 | MSTRBUSDT | surge | 66.13 | 65.76 | -0.56% |
| 2026-12-24T18:28 | XLMUSDT | surge | 0.1195 | 0.1203 | +0.67% |
| 2026-12-24T18:44 | STRKUSDT | surge | 0.06524 | 0.06502 | -0.34% |
| 2026-12-24T18:44 | XRPUSDT | surge | 0.8102 | 0.8111 | +0.11% |
| 2026-12-24T20:37 | SOXSBUSDT | surge | 37.48 | 37.21 | -0.72% |
| 2026-12-25T01:30 | PUMPUSDT | surge | 0.003183 | 0.003118 | -2.04% |
| 2026-12-25T02:02 | ORDIUSDT | surge | 2.305 | 2.281 | -1.04% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
