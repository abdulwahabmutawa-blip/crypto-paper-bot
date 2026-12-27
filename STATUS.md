# Fleet Status — 2026-12-27 UTC

| Bot | Holds | Window change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade, unchanged | $1,027.21 |
| meanrev | HD | No trade; price pinned to last trading day (market closed for weekend) | $870.20 |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, R1-frozen since 10-12 | $726.83 |
| scalper | 6/10 seats | 8→6 seats filled; more cash parked; equity down | $442.93 (vs $453.11) |
| smallwins lab (research sim, no capital) | — | Open observations 740→569; runs 8,592→8,684 | n/a |
| Watcher (sentinel, no capital) | — | Grok risk scan unchanged, still stale | n/a |

## Changed
- **scalper**: seat count dropped from 8/10 to 6/10 (cash up $81.61 → $160.18). Open names now TVKUSDT, CAKEUSDT, SUIUSDT, COWUSDT, ZKCUSDT, NIGHTUSDT — full turnover except TVKUSDT. Equity $453.11 → $442.93 (-$10.18).
- **TVKUSDT** still the same stuck entry, open since 09-12 (now 3.5+ months).
- **smallwins**: open observations 740 → 569 (-171, normal resolve/cap churn); runs 8,592 → 8,684 (+92); resolved capped at 20,000.
- **crypto, meanrev, sentiment**: no position changes.
- Cycle cadence: 50 commits reachable, ~15 min apart, no gaps >20 min. No error/fail/skip/exception terms in any commit message.
- `btc_execution_watch`: still NO_TRADE/observation-only, latest sample 05:04 UTC, nothing qualified.

## Needs a look
- **This checkout's git history only reaches back to 2026-12-26 16:30 UTC** (shallow clone, 50-commit depth) — ~12.5h, not the full 24h this digest covers. Window-change figures above are vs yesterday's STATUS.md baseline, not a verified 24h-ago commit.
- **scalper dropped to 6/10 seats** (was 8/10 yesterday) with $160.18 now in cash — unclear from data alone whether this is lack of qualifying setups or a logic issue; worth a look.
- **scalper equity** ($442.93) remains below the R1 hard-stop reference floor ($750 per kill_criteria.md) — no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan** (`data/sentinel_verdict.json`) and `data/social_radar_state.json`: both still last-dated 2026-10-20 — ~68 days stale, unchanged.
- **Scheduled-task roster mismatch** (recurring, unresolved from prior digests): this digest's stored prompt describes a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher). Per CLAUDE.md and actual cycle commits, the live paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus non-capital utilities. Worth updating the scheduled task's prompt to match.
