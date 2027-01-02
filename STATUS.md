# Fleet Status — 2027-01-02 UTC

| Bot | Holds | Window change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade, unchanged | $1,027.21 |
| meanrev | HD | No trade; NYSE closed (New Year's holiday weekend), price frozen at 12-31 close | $836.40 |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, R1-frozen since 10-12 | $726.83 |
| scalper | 1/10 seats | 10→1 seats, cash $338.56; 20 round trips closed, net ≈ −$7.20 | $424.73 (vs $432.73) |
| smallwins lab (research sim, no capital) | — | Open obs 542→591; runs 9,071→9,148 | n/a |
| Watcher (sentinel, no capital) | — | Grok risk scan unchanged, still stale | n/a |

## Changed
- **scalper**: seats 8/10 → 1/10 (7 closed this window). 20 round trips closed (2,971→2,991): mix of TARGET/STOP/TIME exits, heavy STOP cluster 2027-01-01 21:25–23:44 UTC (9 stop-outs in ~2h). Net ≈ −$7.20 over the 20 trades. Remaining open seat: TVKUSDT, open since 2026-09-12 (now ~112 days, unchanged).
- **smallwins**: open observations 542 → 591 (+49); runs 9,071 → 9,148 (+77); resolved total 20,000.
- **crypto, sentiment**: no trades, no change.
- **meanrev**: no trade, value unchanged at $836.40 — expected, NYSE closed 01-01 (holiday) and 01-02 (Saturday); last HD close is 2026-12-31.
- Cycle cadence: 50 commits in window, 01-01 13:21 → 01-02 05:04 UTC, mostly ~13–18 min apart, except one 150-min gap (15:19 → 17:49 UTC on 01-01). No error/fail/skip/exception terms in any commit message.
- `btc_execution_watch`: still NO_TRADE/observation-only, samples continuing every cycle.

## Needs a look
- **One 150-minute gap** between cycles (2027-01-01 15:19 → 17:49 UTC), vs the usual ~13–18 min cadence — no error text in commit log explains it; worth checking the Actions run history for that window.
- **scalper equity** ($424.73) remains below the R1 hard-stop reference floor ($750 per kill_criteria.md) — no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 2026-10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan** (`data/sentinel_verdict.json`, scan 2026-10-20T16:09) and `data/social_radar_state.json` (last scan 2026-10-20T16:10): both ~74 days stale, unchanged.
- **Scheduled-task roster mismatch** (recurring, unresolved from prior digests): this digest's stored prompt describes a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher). Per CLAUDE.md and actual cycle commits, the live paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus non-capital utilities. Worth updating the scheduled task's prompt to match.
