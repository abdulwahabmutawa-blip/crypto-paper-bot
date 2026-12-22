# Scalper — hyper-aggressive small-wins PAPER bot

**Execution caveat:** retrospective candle-close entries, observed later by a polling bot. This is a signal simulation, not an executable forward-fill record. Do not promote it on the trade count alone.

updated 2026-12-22T21:29:13+00:00 · runs 8230 · equity **$467.25** (-53.28%) · cash $0.00 · open 10/10 · round trips 2729

Rule: 10 seats, +3% target / -3% stop / 24h, cost 0.25%/RT, shapes surge + bottom on 15m candles. Judge on >= 100 round trips.

- hit 48% (break-even 54%) · mean -0.28%/trade · realized $-537.79 · worst day $-50.94 · trades/day 25.3

| shape | n | hit | mean | target% | stop% | time% |
|---|---|---|---|---|---|---|
| surge | 2330 | 49% | -0.28% | 46% | 46% | 8% |
| bottom | 399 | 46% | -0.31% | 41% | 42% | 17% |

## Last 15 round trips
| exit (UTC) | coin | shape | how | hours | net | P&L |
|---|---|---|---|---|---|---|
| 2026-12-22T21:27 | WLFIUSDT | surge | TARGET | 0.0 | +2.75% | $+1.15 |
| 2026-12-22T21:27 | BNCBUSDT | surge | TARGET | 0.5 | +2.75% | $+1.19 |
| 2026-12-22T21:27 | SOXSBUSDT | surge | STOP | 6.2 | -3.25% | $-1.35 |
| 2026-12-22T21:10 | FLUXUSDT | surge | TARGET | 4.0 | +2.75% | $+1.08 |
| 2026-12-22T21:10 | SOMIUSDT | surge | TARGET | 4.8 | +2.75% | $+1.16 |
| 2026-12-22T20:54 | ENAUSDT | bottom | TARGET | 6.5 | +2.75% | $+1.15 |
| 2026-12-22T20:37 | ALGOUSDT | surge | TARGET | 4.2 | +2.75% | $+1.16 |
| 2026-12-22T18:06 | BANKUSDT | surge | TARGET | 0.5 | +2.75% | $+1.08 |
| 2026-12-22T16:59 | MSTRBUSDT | surge | STOP | 1.2 | -3.25% | $-1.32 |
| 2026-12-22T16:59 | AIGENSYNUSDT | surge | STOP | 1.2 | -3.25% | $-1.32 |
| 2026-12-22T16:09 | ALGOUSDT | surge | TARGET | 2.8 | +2.75% | $+1.16 |
| 2026-12-22T15:18 | PROMUSDT | surge | STOP | 0.2 | -3.25% | $-1.35 |
| 2026-12-22T15:18 | BARDUSDT | surge | STOP | 0.8 | -3.25% | $-1.35 |
| 2026-12-22T14:12 | ZKUSDT | bottom | STOP | 13.0 | -3.25% | $-1.32 |
| 2026-12-22T12:14 | BANKUSDT | surge | TARGET | 0.2 | +2.75% | $+1.16 |

## Open seats
| entry (UTC) | coin | shape | entry | mark | unrealized |
|---|---|---|---|---|---|
| 2026-09-12T17:16 | TVKUSDT | surge | 0.05405 | 0.05405 | +0.00% |
| 2026-12-22T00:51 | TRXUSDT | bottom | 0.2771 | 0.2819 | +1.73% |
| 2026-12-22T08:08 | MUBUSDT | bottom | 771.78 | 776.26 | +0.58% |
| 2026-12-22T11:23 | ASTERUSDT | surge | 0.3967 | 0.398 | +0.33% |
| 2026-12-22T18:40 | WUSDT | surge | 0.00629 | 0.00645 | +2.54% |
| 2026-12-22T20:54 | PEPEUSDT | surge | 4.01e-06 | 4.06e-06 | +1.25% |
| 2026-12-22T21:10 | FLUXUSDT | surge | 0.039 | 0.0393 | +0.77% |
| 2026-12-22T21:27 | CHZUSDT | surge | 0.00648 | 0.00656 | +1.23% |
| 2026-12-22T21:27 | WLFIUSDT | surge | 0.0063 | 0.0065 | +3.17% |
| 2026-12-22T21:27 | APTUSDT | surge | 0.3486 | 0.3502 | +0.46% |

_Paper only. $1,000 start, equal stakes = cash / free seats at entry. Entries at the close of the 15m candle that fired; exits on the first later candle touching target or stop (stop first if both), else the 24h close._
