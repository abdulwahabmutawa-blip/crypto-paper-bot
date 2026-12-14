# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-14T04:28:15+00:00 · runs 7629 · equity **$474.27** (-52.57%) · cash $0.00 · open 10/10 · round trips 2545

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-523.22 · worst day $-50.94 · trades/day 25.4

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2166 | 48% | -0.29% | 46% | 47% | 7% |
| bottom | 379 | 46% | -0.29% | 41% | 41% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-14T04:26 | BARDUSDT | bottom | TARGET | 1.8 | +2.75% | $+1.17 |
| 2026-12-14T02:48 | INITUSDT | bottom | TARGET | 0.0 | +2.75% | $+1.17 |
| 2026-12-14T02:31 | JUVUSDT | bottom | TARGET | 14.8 | +2.75% | $+1.14 |
| 2026-12-14T02:15 | CKBUSDT | bottom | TARGET | 1.8 | +2.75% | $+1.13 |
| 2026-12-14T01:59 | SOXLBUSDT | surge | STOP | 19.0 | -3.25% | $-1.43 |
| 2026-12-14T00:22 | TNSRUSDT | bottom | STOP | 0.0 | -3.25% | $-1.38 |
| 2026-12-14T00:06 | KORUBUSDT | surge | STOP | 17.0 | -3.25% | $-1.43 |
| 2026-12-13T22:45 | TRUMPUSDT | surge | STOP | 8.2 | -3.25% | $-1.43 |
| 2026-12-13T22:45 | BIOUSDT | bottom | TIME | 24.0 | -1.46% | $-0.67 |
| 2026-12-13T11:43 | PUMPUSDT | surge | STOP | 3.2 | -3.25% | $-1.39 |
| 2026-12-13T10:53 | ETHFIUSDT | surge | STOP | 3.8 | -3.25% | $-1.43 |
| 2026-12-13T09:13 | MUBARAKUSDT | surge | STOP | 2.0 | -3.25% | $-1.43 |
| 2026-12-13T08:23 | EULUSDT | surge | STOP | 0.5 | -3.25% | $-1.44 |
| 2026-12-13T07:33 | FETUSDT | bottom | TIME | 24.0 | +0.34% | $+0.15 |
| 2026-12-13T06:59 | SKYUSDT | surge | TARGET | 6.5 | +2.75% | $+1.22 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-13T06:59 | UNIUSDT | surge | 4.023 | 3.991 | -0.80% |
| 2026-12-13T06:59 | HYPEUSDT | surge | 61.9 | 60.98 | -1.49% |
| 2026-12-13T09:13 | BTTCUSDT | surge | 3.8e-07 | 3.7e-07 | -2.63% |
| 2026-12-13T10:53 | FILUSDT | surge | 0.4067 | 0.4076 | +0.22% |
| 2026-12-13T22:45 | SPKUSDT | surge | 0.013534 | 0.013527 | -0.05% |
| 2026-12-13T22:45 | RWUSDUSDT | bottom | 1.0001 | 1.0001 | +0.00% |
| 2026-12-14T02:15 | SOXSBUSDT | surge | 49.32 | 49.33 | +0.02% |
| 2026-12-14T02:48 | TIAUSDT | surge | 0.2462 | 0.2439 | -0.93% |
| 2026-12-14T04:26 | TRUMPUSDT | surge | 0.763 | 0.762 | -0.13% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
