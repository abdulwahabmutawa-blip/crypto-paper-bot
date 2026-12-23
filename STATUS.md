# Fleet Status — 2026-12-23 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade, unchanged | $1,027.21 |
| meanrev | HD | SOLD XOM (signal flip) → cash → BOUGHT HD, same day 12-22 | $864.67 (vs $844.03) |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, R1-frozen since 10-12 | $726.83 |
| scalper | 10/10 seats | Seats refilled 5/10→10/10; equity up | $462.97 (vs $452.06) |
| smallwins lab (research sim, no capital) | — | Open observations 542→740 (net +198); resolved capped at 20,000 | n/a |
| Watcher (sentinel, no capital) | — | Grok risk scan unchanged | n/a |

## Changed
- **meanrev**: SOLD XOM ($858.95, "signal flip") → briefly CASH → BOUGHT HD ($856.80), all on 12-22. Value $844.03 → $864.67.
- **scalper**: equity $452.06 → $462.97 (+$10.91); seats 5/10 → 10/10 (more entries than exits this window).
- **smallwins**: open observations 542 → 740 (+198); resolved holds at capped 20,000; runs 8,246 → 8,328.
- **crypto, sentiment**: no position changes — both flat/CASH.
- Cycle cadence: 84 cycle commits across the 24h window (~17 min apart on average) — two gaps over an hour (12-22 10:23→11:27 and 17:03→18:10 UTC, ~64 and ~67 min, ~4 missed cycles each). No other gaps. No error/exception/skip terms in commit messages.

## Needs a look
- **Two cycle gaps today**, ~64 min (ending 11:27 UTC) and ~67 min (ending 18:10 UTC) — cause unknown from commit log alone; no error text in commit messages for either window.
- **scalper equity** ($462.97) remains below the R1 hard-stop reference floor ($750 per kill_criteria.md) — no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- **Watcher's Grok risk scan** (`data/sentinel_verdict.json`): still timestamped 2026-10-20T16:09 UTC — now ~64 days stale.
- `data/exit_audit.jsonl` and `data/social_radar_state.json` (last scan 2026-10-20): no new entries this window — long-standing staleness, unchanged.
- **Scheduled-task roster mismatch (recurring, unresolved from prior digests)**: this digest's stored prompt describes a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher). Per CLAUDE.md and actual cycle commits, the live paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus non-capital utilities (Watcher, smallwins lab, social radar, btc_execution_watch). Worth updating the scheduled task's prompt to match.
