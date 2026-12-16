# Fleet Status — 2026-12-16 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade, unchanged | $1,027.21 |
| meanrev | JPM | No trade; daily mark advanced (12-14 → 12-15 close) | $796.72 (vs $806.71) |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, still R1-frozen since 10-12 | $726.83 |
| scalper | 10/10 seats | 18 round trips closed (4 TARGET, 13 STOP, 1 TIME), net ≈ −$13.54 | $459.54 (vs $471.62) |
| Watcher (sentinel, no capital) | — | Grok risk scan still not refreshed (~57d stale) | n/a |

## Changed
- **scalper**: 18 round-trip exits — 4 TARGET, 13 STOP, 1 TIME; net pnl ≈ −$13.54. Seats stayed 10/10. Equity $471.62 → $459.54.
- **crypto**, **sentiment**: no trades, no position changes, values unchanged.
- **meanrev**: no trade; still holding JPM. Daily mark moved from the 12-14 close ($806.71) to the 12-15 close ($796.72) — a mark update, not a new position.
- **Cycle cadence**: run #1108 ran cycles 07:53–13:30 UTC Dec 15, then stopped. Run #1109 started 03:39 UTC Dec 16 and is still in progress (cycles 03:44–05:10 UTC so far). One unrelated `oracle-cycle` commit at 19:52 UTC Dec 15 — separate workflow, not part of the paper fleet.

## Needs a look
- **Fleet cycle gap, again**: run #1108 finished 13:30:23 UTC Dec 15; run #1109 didn't start until 03:39:34 UTC Dec 16 — a ~14h9m gap with zero fleet cycles. Exceeds `bot.yml`'s documented worst case of 675 min (~11.25h). This is the second day running with a gap of this size (yesterday's digest flagged essentially the same issue, then ~949 min) — looks like a persistent GitHub Actions scheduling problem, not a one-off.
- **scalper equity** ($459.54) remains below the R1 hard-stop floor ($750); no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan**: unchanged since 2026-10-20T16:09 UTC — now ~57 days stale.
- `data/exit_audit.jsonl` has no new entries since 2026-09-10 — unchanged, ~97 days stale.
- **Scheduled-task roster mismatch (recurring, unchanged)**: this digest's stored instructions describe a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher) that doesn't match the actual roster. Per CLAUDE.md and `.github/workflows/bot.yml`, the active paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus the non-capital Watcher; the others are retired/frozen archives, not part of this repo's current fleet.
