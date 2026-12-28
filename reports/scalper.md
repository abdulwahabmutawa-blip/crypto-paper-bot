# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-28T22:37:41+00:00 · runs 8755 · equity **$437.01** (-56.30%) · cash $0.00 · open 10/10 · round trips 2874

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-563.11 · worst day $-50.94 · trades/day 25.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2455 | 48% | -0.29% | 46% | 47% | 8% |
| bottom | 419 | 47% | -0.27% | 41% | 41% | 19% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-28T18:55 | BARDUSDT | surge | TARGET | 4.8 | +2.75% | $+1.07 |
| 2026-12-28T07:41 | SOXSBUSDT | surge | TARGET | 5.2 | +2.75% | $+1.07 |
| 2026-12-28T07:25 | HYPERUSDT | surge | TARGET | 0.8 | +2.75% | $+1.07 |
| 2026-12-28T07:25 | BANKUSDT | surge | TARGET | 1.0 | +2.75% | $+1.07 |
| 2026-12-28T07:25 | MIRAUSDT | bottom | STOP | 5.8 | -3.25% | $-1.24 |
| 2026-12-28T07:25 | BEAMXUSDT | surge | STOP | 23.8 | -3.25% | $-1.30 |
| 2026-12-28T06:18 | LTCUSDT | surge | STOP | 17.5 | -3.25% | $-1.30 |
| 2026-12-28T06:01 | BANKUSDT | surge | TARGET | 1.8 | +2.75% | $+1.06 |
| 2026-12-28T05:11 | ALGOUSDT | bottom | TARGET | 5.2 | +2.75% | $+1.02 |
| 2026-12-28T03:44 | ZILUSDT | surge | STOP | 1.0 | -3.25% | $-1.27 |
| 2026-12-28T03:44 | STRKUSDT | bottom | STOP | 3.5 | -3.25% | $-1.23 |
| 2026-12-28T03:12 | BCHUSDT | surge | STOP | 7.8 | -3.25% | $-1.34 |
| 2026-12-28T02:40 | CRCLBUSDT | surge | STOP | 17.0 | -3.25% | $-1.34 |
| 2026-12-28T01:51 | SOXSBUSDT | surge | TARGET | 0.2 | +2.75% | $+1.05 |
| 2026-12-28T01:51 | HOMEUSDT | surge | TARGET | 2.8 | +2.75% | $+1.04 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-28T03:44 | EULUSDT | bottom | 0.68 | 0.677 | -0.44% |
| 2026-12-28T05:11 | SKYUSDT | surge | 0.04472 | 0.04458 | -0.31% |
| 2026-12-28T05:11 | MSTRBUSDT | bottom | 63.08 | 63.67 | +0.94% |
| 2026-12-28T13:39 | RWUSDUSDT | bottom | 0.9996 | 0.9997 | +0.01% |
| 2026-12-28T21:17 | PREDICTUSDT | surge | 0.7518 | 0.7585 | +0.89% |
| 2026-12-28T21:17 | INTCBUSDT | surge | 58.41 | 58.26 | -0.26% |
| 2026-12-28T21:17 | MONUSDT | surge | 0.009273 | 0.009157 | -1.25% |
| 2026-12-28T21:17 | SFPUSDT | surge | 0.1573 | 0.1578 | +0.32% |
| 2026-12-28T21:33 | ERAUSDT | surge | 0.049 | 0.0492 | +0.41% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
