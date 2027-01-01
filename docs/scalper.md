# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2027-01-01T23:07:39+00:00 · runs 9056 · equity **$425.06** (-57.49%) · cash $301.27 · open 2/10 · round trips 2990

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.29%/trade · realized $-574.02 · worst day $-50.94 · trades/day 25.3

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2555 | 49% | -0.29% | 46% | 47% | 8% |
| bottom | 435 | 46% | -0.28% | 40% | 40% | 20% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2027-01-01T22:49 | TRUMPUSDT | bottom | STOP | 2.0 | -3.25% | $-1.25 |
| 2027-01-01T21:59 | HYPEUSDT | surge | STOP | 3.8 | -3.25% | $-1.26 |
| 2027-01-01T21:59 | FOGOUSDT | surge | STOP | 4.0 | -3.25% | $-1.26 |
| 2027-01-01T21:42 | FETUSDT | surge | STOP | 0.5 | -3.25% | $-1.33 |
| 2027-01-01T21:42 | TAOUSDT | bottom | STOP | 2.0 | -3.25% | $-1.29 |
| 2027-01-01T21:42 | ENAUSDT | surge | STOP | 3.5 | -3.25% | $-1.26 |
| 2027-01-01T21:25 | ZECUSDT | surge | STOP | 2.8 | -3.25% | $-1.22 |
| 2027-01-01T21:25 | 牛来USDT | surge | STOP | 3.2 | -3.25% | $-1.26 |
| 2027-01-01T20:51 | 1000CHEEMSUSDT | surge | TARGET | 1.0 | +2.75% | $+1.09 |
| 2027-01-01T20:35 | TSLABUSDT | surge | TIME | 24.0 | +0.79% | $+0.30 |
| 2027-01-01T20:01 | SPCXBUSDT | surge | TIME | 24.0 | +1.23% | $+0.47 |
| 2027-01-01T19:44 | 1000CHEEMSUSDT | surge | TARGET | 1.5 | +2.75% | $+1.06 |
| 2027-01-01T19:27 | QNTUSDT | surge | TARGET | 1.2 | +2.75% | $+1.06 |
| 2027-01-01T18:20 | PENGUUSDT | surge | STOP | 0.2 | -3.25% | $-1.26 |
| 2027-01-01T17:46 | DASHUSDT | bottom | TARGET | 17.0 | +2.75% | $+1.06 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2027-01-01T20:01 | ZAMAUSDT | bottom | 0.03714 | 0.03625 | -2.40% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
