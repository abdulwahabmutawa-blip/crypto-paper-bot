# Fleet Status — 2026-12-28 UTC

| Bot | Holds | Window change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade, unchanged | $1,027.21 |
| meanrev | HD | No trade; price from last trading day (12-24, holiday week) | $870.20 |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, R1-frozen since 10-12 | $726.83 |
| scalper | 8/10 seats | 6→8 seats filled; cash down, equity down | $433.68 (vs $442.93) |
| smallwins lab (research sim, no capital) | — | Open observations 569→594; runs 8,684→8,770 | n/a |
| Watcher (sentinel, no capital) | — | Grok risk scan unchanged, still stale | n/a |

## Changed
- **scalper**: seats 6/10 → 8/10 (cash $160.18 → $76.99). Open names now TVKUSDT, BEAMXUSDT, LTCUSDT, ALGOUSDT, MIRAUSDT, SOXSBUSDT, EULUSDT, BANKUSDT — full turnover except TVKUSDT. Equity $442.93 → $433.68 (-$9.25).
- **TVKUSDT** still the same stuck entry, open since 09-12 (now ~3.5 months).
- **smallwins**: open observations 569 → 594 (+25); runs 8,684 → 8,770 (+86).
- **crypto, meanrev, sentiment**: no position changes.
- Cycle cadence: 50 commits reachable, ~13-16 min apart, except one 94-min gap (see below). No error/fail/skip/exception terms in any commit message.
- `btc_execution_watch`: still NO_TRADE/observation-only, latest sample 04:58 UTC, nothing qualified.

## Needs a look
- **This checkout's git history only reaches back to 2026-12-27 15:08 UTC** (shallow clone, 50-commit depth) — ~14h, not the full 24h this digest covers. Window-change figures above are vs yesterday's STATUS.md baseline, not a verified 24h-ago commit.
- **One 94-min gap** (12-27 15:08 → 16:42) sits right at this window's oldest edge — can't tell from the data whether it's a real missed cycle or just where the shallow clone cuts off.
- **scalper equity** ($433.68) remains below the R1 hard-stop reference floor ($750 per kill_criteria.md) — no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan** (`data/sentinel_verdict.json`) and `data/social_radar_state.json`: both still last-dated 2026-10-20 — ~69 days stale, unchanged.
- **Scheduled-task roster mismatch** (recurring, unresolved from prior digests): this digest's stored prompt describes a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher). Per CLAUDE.md and actual cycle commits, the live paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus non-capital utilities. Worth updating the scheduled task's prompt to match.
