# Fleet Status — 2027-01-01 UTC

| Bot | Holds | Window change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade, unchanged | $1,027.21 |
| meanrev | HD | No trade; price drift only | $836.40 (vs $833.50) |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, R1-frozen since 10-12 | $726.83 |
| scalper | 8/10 seats | 10/10→8/10; cash $0.00→$78.08 | $432.73 (vs $434.47) |
| smallwins lab (research sim, no capital) | — | Open obs 609→542; runs 9,022→9,071 | n/a |
| Watcher (sentinel, no capital) | — | Grok risk scan unchanged, still stale | n/a |

## Changed
- **scalper**: seats 10/10 → 8/10 (2 closed), cash $0.00 → $78.08. 14 round trips closed (2,957→2,971): mostly TARGET/STOP exits, net roughly flat. TVKUSDT still the same stuck open seat, open since 2026-09-12 (now 111 days).
- **smallwins**: open observations 609 → 542 (-67 resolved); runs 9,022 → 9,071 (+49).
- **crypto, sentiment**: no trades, no change.
- **meanrev**: no trade; value moved only with HD's price ($833.50 → $836.40).
- Cycle cadence: 50 commits in window, 12-31 15:18 → 01-01 05:00 UTC, all ~13-18 min apart, no gaps. No error/fail/skip/exception terms in any commit message.
- `btc_execution_watch`: still NO_TRADE/observation-only, latest sample 2027-01-01 05:00 UTC.

## Needs a look
- **scalper equity** ($432.73) remains below the R1 hard-stop reference floor ($750 per kill_criteria.md) — no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 2026-10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan** (`data/sentinel_verdict.json`, scan 2026-10-20T16:09) and `data/social_radar_state.json` (last scan 2026-10-20T16:10): both ~73 days stale, unchanged.
- **Scheduled-task roster mismatch** (recurring, unresolved from prior digests): this digest's stored prompt describes a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher). Per CLAUDE.md and actual cycle commits, the live paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus non-capital utilities. Worth updating the scheduled task's prompt to match.
