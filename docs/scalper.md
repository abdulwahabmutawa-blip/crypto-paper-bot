# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-08T14:47:15+00:00 · runs 7424 · equity **$493.48** (-50.65%) · cash $0.00 · open 10/10 · round trips 2453

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-502.52 · worst day $-50.94 · trades/day 26.1

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2098 | 49% | -0.28% | 46% | 47% | 7% |
| bottom | 355 | 46% | -0.33% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-08T14:09 | LINEAUSDT | surge | TARGET | 0.2 | +2.75% | $+1.25 |
| 2026-12-08T13:52 | VANAUSDT | surge | TARGET | 0.0 | +2.75% | $+1.25 |
| 2026-12-08T13:33 | KAITOUSDT | surge | STOP | 2.5 | -3.25% | $-1.49 |
| 2026-12-08T13:33 | SENTUSDT | surge | TARGET | 5.8 | +2.75% | $+1.25 |
| 2026-12-08T13:33 | MUBARAKUSDT | bottom | STOP | 5.8 | -3.25% | $-1.45 |
| 2026-12-08T13:33 | HYPEUSDT | bottom | TARGET | 19.0 | +2.75% | $+1.25 |
| 2026-12-08T13:33 | XLMUSDT | surge | TIME | 24.0 | +1.38% | $+0.62 |
| 2026-12-08T06:11 | INITUSDT | surge | TARGET | 1.0 | +2.75% | $+1.26 |
| 2026-12-08T04:45 | APEUSDT | surge | TARGET | 0.5 | +2.75% | $+1.25 |
| 2026-12-08T04:45 | PORTALUSDT | surge | STOP | 0.5 | -3.25% | $-1.48 |
| 2026-12-08T04:45 | WINUSDT | surge | TARGET | 0.8 | +2.75% | $+1.25 |
| 2026-12-08T03:52 | INITUSDT | surge | TARGET | 1.2 | +2.75% | $+1.23 |
| 2026-12-08T03:35 | WINUSDT | surge | TARGET | 0.8 | +2.75% | $+1.23 |
| 2026-12-08T03:18 | HEIUSDT | surge | STOP | 11.0 | -3.25% | $-1.52 |
| 2026-12-08T03:00 | EDENUSDT | surge | TARGET | 0.0 | +2.75% | $+1.23 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-07T14:47 | HBARUSDT | bottom | 0.04944 | 0.04912 | -0.65% |
| 2026-12-08T04:45 | KITEUSDT | surge | 0.0979 | 0.0982 | +0.31% |
| 2026-12-08T05:19 | EWYBUSDT | surge | 147.46 | 146.33 | -0.77% |
| 2026-12-08T06:11 | SKHYBUSDT | surge | 129.28 | 127.92 | -1.05% |
| 2026-12-08T13:33 | ENAUSDT | surge | 0.095 | 0.0918 | -3.37% |
| 2026-12-08T13:33 | OPGUSDT | surge | 0.1332 | 0.1331 | -0.08% |
| 2026-12-08T13:33 | AAVEUSDT | surge | 92.86 | 91.87 | -1.07% |
| 2026-12-08T13:52 | NILUSDT | surge | 0.03781 | 0.03789 | +0.21% |
| 2026-12-08T14:09 | CFXUSDT | surge | 0.02967 | 0.02899 | -2.29% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
