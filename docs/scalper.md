# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-09T00:23:15+00:00 · runs 7440 · equity **$488.18** (-51.18%) · cash $0.00 · open 10/10 · round trips 2462

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-509.58 · worst day $-50.94 · trades/day 25.9

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2105 | 49% | -0.28% | 46% | 47% | 7% |
| bottom | 357 | 45% | -0.34% | 40% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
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
| 2026-12-08T13:33 | MUBARAKUSDT | bottom | STOP | 5.8 | -3.25% | $-1.45 |
| 2026-12-08T13:33 | HYPEUSDT | bottom | TARGET | 19.0 | +2.75% | $+1.25 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-08T04:45 | KITEUSDT | surge | 0.0979 | 0.0991 | +1.23% |
| 2026-12-08T05:19 | EWYBUSDT | surge | 147.46 | 146.58 | -0.60% |
| 2026-12-08T06:11 | SKHYBUSDT | surge | 129.28 | 128.19 | -0.84% |
| 2026-12-08T15:02 | RAREUSDT | surge | 0.01068 | 0.01046 | -2.06% |
| 2026-12-08T16:48 | TAOUSDT | bottom | 151.1 | 149.7 | -0.93% |
| 2026-12-08T16:48 | MONUSDT | bottom | 0.007538 | 0.007514 | -0.32% |
| 2026-12-08T17:24 | MMTUSDT | surge | 0.1061 | 0.1047 | -1.32% |
| 2026-12-08T18:35 | AMZNBUSDT | surge | 260.51 | 259.03 | -0.57% |
| 2026-12-09T00:21 | OPGUSDT | surge | 0.1413 | 0.1417 | +0.28% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
