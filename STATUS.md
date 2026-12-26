# Fleet Status — 2026-12-26 UTC

| Bot | Holds | Window change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade, unchanged | $1,027.21 |
| meanrev | HD | No trade, value flat | $870.20 |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, R1-frozen since 10-12 | $726.83 |
| scalper | 8/10 seats | 6 seats rotated; 2 seats sit in cash; equity down | $453.11 (vs $458.06) |
| smallwins lab (research sim, no capital) | — | Open observations 461→740; runs 8,543→8,592 | n/a |
| Watcher (sentinel, no capital) | — | Grok risk scan unchanged, still stale | n/a |

## Changed
- **scalper**: 6 of 10 seats turned over (new: NVDABUSDT, ONDOUSDT, MAGICUSDT, TIAUSDT, KAVAUSDT, TOWNSUSDT). Only 8/10 seats are filled — 2 sit in cash ($81.61 of the $453.11 total), down from the usual 10/10. **TVKUSDT** still the same stuck entry, open since 09-12. Equity $458.06 → $453.11 (-$4.95).
- **smallwins**: open observations 461 → 740 (+279); runs 8,543 → 8,592 (+49); resolved stays capped at 20,000.
- **crypto, meanrev, sentiment**: no position changes — crypto/sentiment flat CASH, meanrev still holding HD with no new trade.
- Cycle cadence: 50 cycle commits, ~16-17 min apart. One gap of **~53 min** (12-25 16:02→16:56 UTC, ~3 missed cycles). No error/exception/skip terms in any commit message.

## Needs a look
- **This checkout's git history only reaches back to 2026-12-25 15:15 UTC** (shallow clone, 50-commit depth) — about 13.8h, not the full 24h this digest is supposed to cover. All "window change" figures above compare against that earliest available commit, not a true 24h-ago baseline.
- **scalper is at 8/10 seats**, not the usual 10/10, with $81.61 sitting in cash — unclear from the data alone whether that's just no qualifying setups right now or a logic issue; worth a look.
- **scalper's TVKUSDT position** (shape "surge") still open since **2026-09-12** — over 3.5 months — against the bot's stated +3%/-3%/24h protocol. Still stuck, not resolved.
- **scalper equity** ($453.11) remains below the R1 hard-stop reference floor ($750 per kill_criteria.md) — no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan** (`data/sentinel_verdict.json`) and `data/social_radar_state.json`: both still last-dated 2026-10-20 — ~67 days stale, unchanged.
- **Scheduled-task roster mismatch** (recurring, unresolved from prior digests): this digest's stored prompt describes a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher). Per CLAUDE.md and actual cycle commits, the live paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus non-capital utilities. Worth updating the scheduled task's prompt to match.
