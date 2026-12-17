# Fleet Status — 2026-12-17 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade, unchanged | $1,027.21 |
| meanrev | XOM | Position change: JPM stopped out, bought XOM | $794.39 (vs $796.72) |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, still R1-frozen since 10-12 | $726.83 |
| scalper | 10/10 seats | 11 round trips closed (2,581→2,592) | $455.24 (vs $454.90) |
| Watcher (sentinel, no capital) | — | Grok risk scan still not refreshed (~58d stale) | n/a |

## Changed
- **meanrev**: SELL JPM at $288.99 — trailing stop, fell 12% from high-water $329.58 → CASH → BUY XOM at $146.07 ($790.77). First position change in ~4 weeks (prior trade was NVDA→JPM on 11-20).
- **scalper**: 11 round-trip exits in the window (round_trips 2,581 → 2,592); equity roughly flat $454.90 → $455.24. Seats stayed 10/10.
- **crypto**, **sentiment**: no trades, no position changes, values unchanged.
- **Cycle cadence**: 50 cycle commits in the window, ran normally. Two gaps — 09:27→14:59 UTC (~5h32m) and 20:42→22:40 UTC (~1h58m) — both well inside `bot.yml`'s documented normal range (median 263min, max 675min accepted-start gaps), so not flagged as anomalies today. One unrelated `oracle` commit at 12:01 UTC — separate workflow, not part of the paper fleet.

## Needs a look
- **scalper equity** ($455.24) remains below the R1 hard-stop floor ($750); no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan**: unchanged since 2026-10-20T16:09 UTC — now ~58 days stale.
- `data/exit_audit.jsonl` has no new entries since 2026-09-10 — unchanged, ~98 days stale.
- **Scheduled-task roster mismatch (recurring, unchanged)**: this digest's stored instructions describe a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher) that doesn't match the actual roster. Per CLAUDE.md and `.github/workflows/bot.yml`, the active paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus the non-capital Watcher; the names trend/regime/congress/commodity/allweather/hype/Hunter correspond to retired/frozen archive dashboards in this repo, not current ones.
