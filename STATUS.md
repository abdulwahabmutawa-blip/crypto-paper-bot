# Fleet Status — 2026-12-22 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade, unchanged | $1,027.21 |
| meanrev | XOM | No trade; still holding XOM (entered 12-16); data_asof 12-21 | $844.03 |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, R1-frozen since 10-12 | $726.83 |
| scalper | 5/10 seats | Round trips closed, seats thinned 10/10→5/10; equity down | $452.06 (vs $458.31) |
| smallwins lab (research sim, no capital) | — | Open observations 578→542 (net -36); resolved capped at 20,000 | n/a |
| Watcher (sentinel, no capital) | — | Grok risk scan unchanged | n/a |

## Changed
- **scalper**: equity $458.31 → $452.06 (-$6.25); seats 10/10 → 5/10 (more exits than entries this window).
- **smallwins**: open observations fell 578 → 542 (net -36); resolved count holds at capped 20,000; runs now 8,246.
- **crypto, sentiment**: no position changes — both flat/CASH.
- **meanrev**: no trade; still holding XOM from 12-16; mark-to-market value is as of 12-21 close.
- Cycle cadence: 86 cycle commits across the full 24h window (~16 min apart on average) — one gap of ~79 min (12-21 21:55 → 23:13 UTC), equivalent to ~4 missed cycles. No other gaps. No error/exception/skip terms in commit messages.

## Needs a look
- **One cycle gap, 12-21 21:55→23:13 UTC (~79 min, ~4 missed cycles)** — cause unknown from commit log alone; no error text in commit messages for that window.
- **scalper equity** ($452.06) continues trending down, still below the R1 hard-stop reference floor ($750 per kill_criteria.md) — no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- **meanrev**: `data_asof` 2026-12-21 is one day behind this digest's run time — expected pre-US-open Monday behavior, not a bot error.
- **Watcher's Grok risk scan** (`data/sentinel_verdict.json`): still timestamped 2026-10-20T16:09 UTC — now ~63 days stale.
- `data/exit_audit.jsonl` and `data/social_radar_state.json` (last scan 2026-10-20): no new entries this window — long-standing staleness, unchanged.
- **Scheduled-task roster mismatch (recurring)**: this digest's stored prompt describes a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher). Per CLAUDE.md and actual cycle commits, the live paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus non-capital utilities (Watcher, smallwins lab, social radar, btc_execution_watch). Worth updating the scheduled task's prompt to match.
