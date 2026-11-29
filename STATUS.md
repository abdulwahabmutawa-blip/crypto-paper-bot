# Fleet Status — 2026-11-29 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | Unchanged since 11-12, no trade | $1,027.21 |
| meanrev | JPM | No trade; price still at Fri 11-27 close (weekend, no feed) | $885.55 |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, still R1-frozen since 10-12 | $726.83 |
| scalper | 9/10 seats | 10 round trips closed (1 TARGET, 5 STOP, 4 TIME) | $486.24 (vs $493.72 yday) |
| Watcher (sentinel, no capital) | — | Grok risk scan still NOT refreshed (~949h / ~39.5d stale) | n/a |

## Changed
- **scalper**: 10 closed round trips in the window (target: TLMUSDT; stops: OPGUSDT, NIGHTUSDT, ATMUSDT, YBUSDT, ONDOUSDT; time-exits: TSLABUSDT, DRAMBUSDT, MUBUSDT, ANTBUSDT). Equity $493.72 → $486.24 (net −$7.48, closed-trade pnl −$6.18). Seats refilled from 7/10 to 9/10.
- **meanrev**: no new trade; still holding JPM. Value unchanged at $885.55 — price feed hasn't advanced past Friday 11-27's close (US equity markets closed over the weekend, expected).
- **crypto, sentiment**: no trades, no position changes.
- Routine data refreshes (`social_radar.md`, `smallwins.md`, `announcements.json`, btc execution samples): nothing abnormal.

## Needs a look
- **Cycle gap**: ~1h58m (19:46→21:44 UTC 11-28) between cycles — above the usual ~16min cron cadence. No error text in commit messages.
- **Watcher's Grok risk scan**: unchanged since 2026-10-20T16:09 UTC — now ~949h (~39.5 days) stale.
- **scalper seat TVKUSDT**: still open since 2026-09-12 (~78 days), past the bot's 24h hold cap — known unresolved bug, unchanged.
- **scalper equity** ($486.24) remains below the R1 hard-stop floor ($750); no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- `exit_auditor`'s `data/exit_audit.jsonl` has no new entries since 2026-09-10 — ~80 days stale.
- **Scheduled-task roster mismatch (recurring)**: this digest's stored instructions describe a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher) that doesn't match the actual roster. Per CLAUDE.md, the active paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus the non-capital Watcher; the others are retired/frozen archives.
