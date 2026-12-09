# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-09T05:12:07+00:00 · runs 7457 · equity **$486.28** (-51.37%) · cash $0.00 · open 10/10 · round trips 2464

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-507.94 · worst day $-50.94 · trades/day 25.9

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2107 | 49% | -0.28% | 46% | 47% | 7% |
| bottom | 357 | 45% | -0.34% | 40% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-09T05:10 | KITEUSDT | surge | TIME | 24.0 | +0.77% | $+0.35 |
| 2026-12-09T01:13 | OPGUSDT | surge | TARGET | 0.5 | +2.75% | $+1.28 |
| 2026-12-09T00:21 | OPGUSDT | surge | TARGET | 7.5 | +2.75% | $+1.25 |
| 2026-12-08T18:35 | ANTBUSDT | surge | STOP | 0.5 | -3.25% | $-1.41 |
| 2026-12-08T17:59 | STRKUSDT | bottom | STOP | 1.0 | -3.25% | $-1.46 |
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

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-08T05:19 | EWYBUSDT | surge | 147.46 | 146.41 | -0.71% |
| 2026-12-08T06:11 | SKHYBUSDT | surge | 129.28 | 127.2 | -1.61% |
| 2026-12-08T15:02 | RAREUSDT | surge | 0.01068 | 0.01041 | -2.53% |
| 2026-12-08T16:48 | TAOUSDT | bottom | 151.1 | 148.6 | -1.65% |
| 2026-12-08T16:48 | MONUSDT | bottom | 0.007538 | 0.007459 | -1.05% |
| 2026-12-08T17:24 | MMTUSDT | surge | 0.1061 | 0.1039 | -2.07% |
| 2026-12-08T18:35 | AMZNBUSDT | surge | 260.51 | 257.18 | -1.28% |
| 2026-12-09T01:13 | OPGUSDT | surge | 0.144 | 0.1416 | -1.67% |
| 2026-12-09T05:10 | HBARUSDT | bottom | 0.04735 | 0.0472 | -0.32% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
