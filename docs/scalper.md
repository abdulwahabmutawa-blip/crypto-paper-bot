# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-08T17:26:27+00:00 · runs 7433 · equity **$488.87** (-51.11%) · cash $0.00 · open 10/10 · round trips 2459

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-507.96 · worst day $-50.94 · trades/day 26.2

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2103 | 49% | -0.28% | 46% | 47% | 7% |
| bottom | 356 | 46% | -0.33% | 40% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-08T17:06 | AAVEUSDT | surge | STOP | 3.2 | -3.25% | $-1.47 |
| 2026-12-08T16:48 | NILUSDT | surge | STOP | 2.8 | -3.25% | $-1.52 |
| 2026-12-08T15:55 | LINEAUSDT | surge | TARGET | 0.5 | +2.75% | $+1.19 |
| 2026-12-08T15:38 | CFXUSDT | surge | STOP | 1.2 | -3.25% | $-1.52 |
| 2026-12-08T15:02 | ENAUSDT | surge | STOP | 1.2 | -3.25% | $-1.47 |
| 2026-12-08T15:02 | HBARUSDT | bottom | TIME | 24.0 | -1.50% | $-0.65 |
| 2026-12-08T14:09 | LINEAUSDT | surge | TARGET | 0.2 | +2.75% | $+1.25 |
| 2026-12-08T13:52 | VANAUSDT | surge | TARGET | 0.0 | +2.75% | $+1.25 |
| 2026-12-08T13:33 | KAITOUSDT | surge | STOP | 2.5 | -3.25% | $-1.49 |
| 2026-12-08T13:33 | SENTUSDT | surge | TARGET | 5.8 | +2.75% | $+1.25 |
| 2026-12-08T13:33 | MUBARAKUSDT | bottom | STOP | 5.8 | -3.25% | $-1.45 |
| 2026-12-08T13:33 | HYPEUSDT | bottom | TARGET | 19.0 | +2.75% | $+1.25 |
| 2026-12-08T13:33 | XLMUSDT | surge | TIME | 24.0 | +1.38% | $+0.62 |
| 2026-12-08T06:11 | INITUSDT | surge | TARGET | 1.0 | +2.75% | $+1.26 |
| 2026-12-08T04:45 | APEUSDT | surge | TARGET | 0.5 | +2.75% | $+1.25 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-08T04:45 | KITEUSDT | surge | 0.0979 | 0.0984 | +0.51% |
| 2026-12-08T05:19 | EWYBUSDT | surge | 147.46 | 145.45 | -1.36% |
| 2026-12-08T06:11 | SKHYBUSDT | surge | 129.28 | 127.51 | -1.37% |
| 2026-12-08T13:33 | OPGUSDT | surge | 0.1332 | 0.133 | -0.15% |
| 2026-12-08T15:02 | RAREUSDT | surge | 0.01068 | 0.01051 | -1.59% |
| 2026-12-08T16:48 | STRKUSDT | bottom | 0.05104 | 0.05029 | -1.47% |
| 2026-12-08T16:48 | TAOUSDT | bottom | 151.1 | 151 | -0.07% |
| 2026-12-08T16:48 | MONUSDT | bottom | 0.007538 | 0.007464 | -0.98% |
| 2026-12-08T17:24 | MMTUSDT | surge | 0.1061 | 0.1055 | -0.57% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
