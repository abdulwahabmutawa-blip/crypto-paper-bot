# Fleet Status — 2026-11-30 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | Unchanged since 11-12, no trade | $1,027.21 |
| meanrev | JPM | No trade; price still at Fri 11-27 close (no new bar yet) | $885.55 |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, still R1-frozen since 10-12 | $726.83 |
| scalper | 10/10 seats | 27 round trips closed (16 TARGET, 11 STOP) | $493.34 (vs $486.24 yday) |
| Watcher (sentinel, no capital) | — | Grok risk scan still NOT refreshed (~973h / ~40.5d stale) | n/a |

## Changed
- **scalper**: 27 closed round trips in the window — 16 TARGET, 11 STOP, 0 TIME. Net pnl +$3.35. Equity $486.24 → $493.34. Seats stayed full at 10/10 (new entries: QQQBUSDT, MUBUSDT, ZAMAUSDT, SKHYBUSDT, ANTBUSDT).
- **crypto, meanrev, sentiment**: no trades, no position changes.
- Routine data refreshes (`social_radar.md`, `smallwins.md`, `announcements.json`, btc execution samples): nothing abnormal.

## Needs a look
- **Cycle gap**: ~2h29m (16:44→19:13 UTC 11-29) between cycles — above the usual ~16min cron cadence. No error text in commit messages.
- **Watcher's Grok risk scan**: unchanged since 2026-10-20T16:09 UTC — now ~973h (~40.5 days) stale.
- **scalper seat TVKUSDT**: still open since 2026-09-12 (~78 days), past the bot's 24h hold cap — known unresolved bug, unchanged.
- **scalper equity** ($493.34) remains below the R1 hard-stop floor ($750); no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- `exit_auditor`'s `data/exit_audit.jsonl` has no new entries since 2026-09-10 — ~81 days stale.
- **Scheduled-task roster mismatch (recurring)**: this digest's stored instructions describe a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher) that doesn't match the actual roster. Per CLAUDE.md, the active paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus the non-capital Watcher; the others are retired/frozen archives.
