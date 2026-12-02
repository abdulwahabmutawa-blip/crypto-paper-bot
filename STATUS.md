# Fleet Status — 2026-12-02 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | Unchanged since 11-12, no trade | $1,027.21 |
| meanrev | JPM | Fresh daily bar landed 12-01; no trade | $892.97 (vs $883.76) |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, still R1-frozen since 10-12 | $726.83 |
| scalper | 10/10 seats | 5 round trips closed (3 TARGET, 1 STOP, 1 TIME) | $504.57 (vs $505.75) |
| Watcher (sentinel, no capital) | — | Grok risk scan still NOT refreshed (~42.5d stale) | n/a |

## Changed
- **scalper**: 5 closed round trips — 3 TARGET, 1 STOP, 1 TIME. Net round-trip pnl +$2.46. Equity $505.75 → $504.57 (open-seat marks moved against it). Seats stayed full at 10/10 (new entries COINBUSDT, STXUSDT, GRAMUSDT, INTCBUSDT, NVDABUSDT).
- **meanrev**: fresh daily bar (12-01); value $883.76 → $892.97, still holding JPM, no trade.
- **crypto, sentiment**: no trades, no position changes.
- Routine data refreshes (`social_radar.md`, `smallwins.md`, `btc_execution` samples): nothing abnormal — latest BTC execution probe still NO_TRADE.

## Needs a look
- **Cycle gap, larger than the recent pattern**: last `paper-trade-cycle` Actions run ended 2026-12-01 18:00 UTC; no new run has started as of this digest (2026-12-02 05:13 UTC) — an ~11h gap, vs the ~7-7.5h gaps seen the two preceding days. No failed/stuck run shows in the Actions API; it just hasn't started yet.
- **Watcher's Grok risk scan**: unchanged since 2026-10-20T16:09 UTC — now ~42.5 days stale (was ~41.5 days yesterday).
- **scalper seat TVKUSDT**: still open since 2026-09-12 (~81 days), past the bot's 24h hold cap — known unresolved bug, unchanged.
- **scalper equity** ($504.57) remains below the R1 hard-stop floor ($750); no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- `exit_auditor`'s `data/exit_audit.jsonl` has no new entries since 2026-09-10 — ~83 days stale.
- **Scheduled-task roster mismatch (recurring)**: this digest's stored instructions describe a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher) that doesn't match the actual roster. Per CLAUDE.md, the active paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus the non-capital Watcher; the others are retired/frozen archives.
