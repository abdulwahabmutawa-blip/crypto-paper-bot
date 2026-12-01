# Fleet Status — 2026-12-01 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | Unchanged since 11-12, no trade | $1,027.21 |
| meanrev | JPM | New bar landed 11-30 (was stale Fri 11-27 close); no trade | $883.76 (vs $885.55) |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, still R1-frozen since 10-12 | $726.83 |
| scalper | 10/10 seats | 25 round trips closed (18 TARGET, 5 STOP, 2 TIME) | $505.75 (vs $493.34 yday) |
| Watcher (sentinel, no capital) | — | Grok risk scan still NOT refreshed (~997h / ~41.5d stale) | n/a |

## Changed
- **scalper**: 25 closed round trips in the window — 18 TARGET, 5 STOP, 2 TIME. Net round-trip pnl +$15.07. Equity $493.34 → $505.75. Seats stayed full at 10/10 (new entries incl. TSLABUSDT, SPCXBUSDT, MSTRBUSDT, EWYBUSDT, NBISBUSDT, NEOUSDT, ONGUSDT, FILUSDT, ORCAUSDT).
- **meanrev**: got a fresh daily bar (11-30) after sitting on Friday's close; value ticked down $885.55 → $883.76, still holding JPM, no trade.
- **crypto, sentiment**: no trades, no position changes.
- Routine data refreshes (`social_radar.md`, `smallwins.md`, `btc_execution` samples): nothing abnormal — latest BTC execution probe still NO_TRADE.

## Needs a look
- **Cycle gap**: ~7h30m (16:18→23:48 UTC 11-30) with no `paper-trade-cycle` workflow run active (confirmed via Actions API — prior run ended 16:18, next started 23:43). All runs completed/succeeded; this is a scheduling gap, not a failure. A ~106–110 min gap also occurred twice earlier the same day (07:05→08:56→10:42).
- **Watcher's Grok risk scan**: unchanged since 2026-10-20T16:09 UTC — now ~997h (~41.5 days) stale.
- **scalper seat TVKUSDT**: still open since 2026-09-12 (~80 days), past the bot's 24h hold cap — known unresolved bug, unchanged.
- **scalper equity** ($505.75) remains below the R1 hard-stop floor ($750); no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- `exit_auditor`'s `data/exit_audit.jsonl` has no new entries since 2026-09-10 — ~82 days stale.
- **Scheduled-task roster mismatch (recurring)**: this digest's stored instructions describe a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher) that doesn't match the actual roster. Per CLAUDE.md, the active paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus the non-capital Watcher; the others are retired/frozen archives.
