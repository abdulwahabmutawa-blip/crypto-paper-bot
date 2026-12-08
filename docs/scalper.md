# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-08T05:21:38+00:00 · runs 7410 · equity **$494.19** (-50.58%) · cash $45.84 · open 9/10 · round trips 2445

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-506.45 · worst day $-50.94 · trades/day 26.0

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2092 | 49% | -0.28% | 46% | 47% | 7% |
| bottom | 353 | 46% | -0.33% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-08T04:45 | APEUSDT | surge | TARGET | 0.5 | +2.75% | $+1.25 |
| 2026-12-08T04:45 | PORTALUSDT | surge | STOP | 0.5 | -3.25% | $-1.48 |
| 2026-12-08T04:45 | WINUSDT | surge | TARGET | 0.8 | +2.75% | $+1.25 |
| 2026-12-08T03:52 | INITUSDT | surge | TARGET | 1.2 | +2.75% | $+1.23 |
| 2026-12-08T03:35 | WINUSDT | surge | TARGET | 0.8 | +2.75% | $+1.23 |
| 2026-12-08T03:18 | HEIUSDT | surge | STOP | 11.0 | -3.25% | $-1.52 |
| 2026-12-08T03:00 | EDENUSDT | surge | TARGET | 0.0 | +2.75% | $+1.23 |
| 2026-12-08T02:43 | BOMEUSDT | surge | TIME | 24.0 | -2.30% | $-1.05 |
| 2026-12-08T02:25 | INITUSDT | surge | TARGET | 1.0 | +2.75% | $+1.21 |
| 2026-12-08T02:25 | LUNCUSDT | surge | STOP | 5.8 | -3.25% | $-1.43 |
| 2026-12-08T02:25 | SOXSBUSDT | surge | STOP | 10.8 | -3.25% | $-1.44 |
| 2026-12-08T02:25 | ALLOUSDT | surge | TARGET | 23.5 | +2.75% | $+1.28 |
| 2026-12-07T17:40 | CRCLBUSDT | surge | STOP | 1.5 | -3.25% | $-1.48 |
| 2026-12-07T17:22 | ONEUSDT | surge | TARGET | 0.0 | +2.75% | $+1.21 |
| 2026-12-07T17:05 | SOMIUSDT | surge | STOP | 1.0 | -3.25% | $-1.48 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-07T12:11 | XLMUSDT | surge | 0.1231 | 0.1221 | -0.81% |
| 2026-12-07T14:47 | HBARUSDT | bottom | 0.04944 | 0.04874 | -1.42% |
| 2026-12-07T17:22 | HYPEUSDT | bottom | 58.48 | 59.36 | +1.50% |
| 2026-12-08T02:25 | MUBARAKUSDT | bottom | 0.02612 | 0.02635 | +0.88% |
| 2026-12-08T03:52 | SENTUSDT | surge | 0.02305 | 0.0232 | +0.65% |
| 2026-12-08T04:45 | INITUSDT | surge | 0.12525 | 0.1269 | +1.32% |
| 2026-12-08T04:45 | KITEUSDT | surge | 0.0979 | 0.0971 | -0.82% |
| 2026-12-08T05:19 | EWYBUSDT | surge | 147.46 | 147.51 | +0.03% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
