# Fleet Status — 2026-12-03 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | Unchanged since 11-12, no trade | $1,027.21 |
| meanrev | JPM | Fresh daily bar landed 12-02; no trade | $894.24 (vs $892.97) |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, still R1-frozen since 10-12 | $726.83 |
| scalper | 10/10 seats | 16 round trips closed (7 TARGET, 8 STOP, 1 TIME) | $503.20 (vs $504.57) |
| Watcher (sentinel, no capital) | — | Grok risk scan still NOT refreshed (~43.5d stale) | n/a |

## Changed
- **scalper**: 16 closed round trips — 7 TARGET, 8 STOP, 1 TIME. Net round-trip pnl −$2.88. Equity $504.57 → $503.20. Seats stayed full at 10/10 (new entries TRUMPUSDT, PORTALUSDT, LTCUSDT, AMZNBUSDT, BOMEUSDT, SENTUSDT, ORDIUSDT, FILUSDT, YBUSDT).
- **meanrev**: fresh daily bar (12-02); value $892.97 → $894.24, still holding JPM, no trade.
- **crypto, sentiment**: no trades, no position changes.
- All of the above activity happened by 16:48 UTC on 12-02; nothing has run since (see below).

## Needs a look
- **Cycle gap, worse than yesterday's**: last `paper-trade-cycle` Actions run completed 2026-12-02 16:48 UTC; no new run has started as of this digest (2026-12-03 05:13 UTC) — a ~12.5h gap, vs the ~11h gap flagged yesterday and the ~7-7.5h gaps seen before that. No failed/stuck run shows in the Actions API; it just hasn't started. All bot values above are last-known-as-of-16:48, not live.
- **Watcher's Grok risk scan**: unchanged since 2026-10-20T16:09 UTC — now ~43.5 days stale (was ~42.5 days yesterday).
- **scalper seat TVKUSDT**: still open since 2026-09-12 (~82 days), past the bot's 24h hold cap — known unresolved bug, unchanged.
- **scalper equity** ($503.20) remains below the R1 hard-stop floor ($750); no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- `exit_auditor`'s `data/exit_audit.jsonl` has no new entries since 2026-09-10 — ~84 days stale.
- **Scheduled-task roster mismatch (recurring)**: this digest's stored instructions describe a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher) that doesn't match the actual roster. Per CLAUDE.md, the active paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus the non-capital Watcher; the others are retired/frozen archives.
