# Fleet Status — 2026-12-14 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade, unchanged | $1,027.21 |
| meanrev | JPM | No trade; no new daily mark yet (data_asof still 12-11, Mon cycle ran pre-open) | $830.93 |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, still R1-frozen since 10-12 | $726.83 |
| scalper | 10/10 seats | 18 round trips closed (5 TARGET, 11 STOP, 2 TIME), net −$10.43 | $474.27 (vs $485.83) |
| Watcher (sentinel, no capital) | — | Grok risk scan still not refreshed (~54d stale) | n/a |

## Changed
- **scalper**: 18 round-trip exits this window — 5 TARGET, 11 STOP, 2 TIME; net pnl −$10.43. Seats filled 7/10 → 10/10 (more opens than closes). Equity $485.83 → $474.27 (−$11.56).
- **crypto**, **sentiment**: no trades, no position changes, values unchanged.
- **meanrev**: no trade; still holding JPM (2.7432 units, bought 11-20 @ $318.25). No new daily mark yet — markets hadn't opened at the last cycle (04:26 UTC); last mark remains Fri 12-11 close.
- **Cycle cadence**: 45 fleet cycles in the window, roughly every 16-20 min, plus one supervisor log (23:39 local) and one unrelated `oracle-bot` commit (13:50 UTC) outside the paper fleet. One gap of ~10h11m (12:37 → 22:48 UTC) — within the documented queue-throttling range, not a new issue.

## Needs a look
- **scalper equity** ($474.27) remains below the R1 hard-stop floor ($750); no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan**: unchanged since 2026-10-20T16:09 UTC — now ~54 days (~1309h) stale.
- `data/exit_audit.jsonl` has no new entries since 2026-09-10 — ~95 days stale, unchanged.
- **Scheduled-task roster mismatch (recurring, unchanged)**: this digest's stored instructions describe a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher) that doesn't match the actual roster. Per CLAUDE.md and `.github/workflows/bot.yml`, the active paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus the non-capital Watcher; the others are retired/frozen archives, not part of this repo's current fleet.
