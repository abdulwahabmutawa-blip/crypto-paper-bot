# Fleet Status — 2026-12-04 UTC

| Bot | Holds | 24h change | Value |
|---|---|---|---|
| crypto (BTC tide gauge v4) | CASH | No trade | $1,027.21 |
| meanrev | JPM | Fresh daily bar (12-03); no trade | $883.34 (vs $891.94) |
| sentiment (Watcher + sentinel_trader) | CASH | Unchanged, still R1-frozen since 10-12 | $726.83 |
| scalper | 1/10 seats | 9 round trips closed (1 TARGET, 8 STOP); no new entries since | $493.41 (vs $503.20) |
| Watcher (sentinel, no capital) | — | Grok risk scan still NOT refreshed (~45d stale) | n/a |

## Changed
- **scalper**: 9 round trips closed in one batch at 13:17:14 UTC Dec 3 — 1 TARGET, 8 STOP. Net round-trip pnl −$10.84. Seats dropped 10/10 → 1/10 (only the stuck TVKUSDT remains open). No new entries since that batch close, through the last 6 cycles (up to 19:00 UTC Dec 3).
- **meanrev**: fresh daily bar (12-03); value $891.94 → $883.34, still holding JPM, no trade.
- **crypto, sentiment**: no trades, no position changes.
- A separate "oracle" subsystem (predict-only forecasting experiment, not part of the paper fleet) ran its own cycle at 01:28 UTC Dec 4 — not covered by this digest.
- All fleet activity above happened by 19:00:36 UTC on 12-03; nothing has run since (see below).

## Needs a look
- **scalper not refilling seats**: 9 of 10 seats closed at 13:17 UTC Dec 3, but zero new entries opened through the remaining cycles that day (last cycle 19:00 UTC) — 9 seats sat empty for ~6h of cycles. Possibly a signal-availability issue or a stuck gate; unconfirmed from the data alone.
- **Cycle gap**: last `paper-trade-cycle` Actions run completed 2026-12-03 19:00:36 UTC; no new run has started as of this digest (2026-12-04 05:13 UTC) — a ~10.2h gap, within the same recurring multi-hour gap pattern flagged on prior days. All bot values above are last-known-as-of-19:00, not live.
- **Watcher's Grok risk scan**: unchanged since 2026-10-20T16:09 UTC — now ~45 days stale (was ~43.5 days two days ago).
- **scalper seat TVKUSDT**: still open since 2026-09-12 (~83 days), past the bot's 24h hold cap — known unresolved bug, unchanged.
- **scalper equity** ($493.41) remains below the R1 hard-stop floor ($750); no retirement action taken (known open item, human call).
- **sentiment** remains R1-frozen in CASH at $726.83 since 10-12; un-freeze or formal retirement still undecided.
- `exit_auditor`'s `data/exit_audit.jsonl` has no new entries since 2026-09-10 — ~85 days stale.
- **Scheduled-task roster mismatch (recurring)**: this digest's stored instructions describe a 9-bot fleet (trend, regime, congress, meanrev, commodity, allweather, hype, Hunter, Watcher) that doesn't match the actual roster. Per CLAUDE.md, the active paper fleet is 4 books — crypto, meanrev, sentiment, scalper — plus the non-capital Watcher; the others are retired/frozen archives.
