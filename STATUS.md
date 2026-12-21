# Fleet Status — 2026-12-21 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade, unchanged | $1,027.21 |
| meanrev | XOM | No trade; still holding XOM (entered 12-16); data_asof still 12-18 (Fri close, Mon pre-open) | $834.94 (as of 12-18 close) |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, R1-frozen since 10-12 | $726.83 |
| scalper | 10/10 seats | ~49 round trips closed this window; equity down | $458.31 (vs $467.12) |
| smallwins lab (research sim, no capital) | — | Open observations 711→578 (net -133); resolved capped at 20,000 | n/a |
| Watcher (sentinel, no capital) | — | Grok risk scan unchanged | n/a |

## Changed
- **scalper**: equity $467.12 → $458.31 (-$8.81); runs 8,042→8,091 (+49); seats stayed full (9/10→10/10).
- **smallwins**: open observations fell 711→578 (net -133, more resolved than opened this window); resolved count holds at capped 20,000; runs 8,112→8,161 (+49).
- **crypto, meanrev, sentiment**: no position changes — crypto/sentiment flat, meanrev still holding XOM from 12-16.
- Cycle cadence: 50 cycle commits across the 24h window, ~15.5 min apart average, max gap ~18 min — no missed or failed cycles detected. No error/exception/skip terms in commit messages.

## Needs a look
- **scalper equity** ($458.31) continues trending down, still below the R1 hard-stop reference floor ($750 per kill_criteria.md) — no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- **meanrev**: `data_asof` is 2026-12-18 — expected pre-US-open Monday (markets not yet open at run time), not a bot error; mark-to-market value shown is as of Friday's close.
- **Watcher's Grok risk scan** (`data/sentinel_verdict.json`): still timestamped 2026-10-20T16:09 UTC — now ~62 days stale.
- `data/exit_audit.jsonl`: no new entries in the window (last real entry still 2026-09-09/10) — long-standing staleness, unchanged.
- **Scheduled-task roster mismatch (recurring)**: this digest's stored prompt describes a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher). Per CLAUDE.md and actual cycle commits, the live paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus non-capital utilities (Watcher, smallwins lab, social radar, btc_execution_watch). Worth updating the scheduled task's prompt to match.
