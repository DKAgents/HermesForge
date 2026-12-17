---
type: insight
date: 2026-12-15
actionability: 4
connection_type: creates_filter
domains: [indicators, patterns, rules]
sources: ["N043-flag-and-pennant-summary-characteristics", "R082-breakouts-must-be-accompanied-by-heavy-volume", "N013-volume-as-a-filter-for-false-breakouts"]
seed_id: vol_diverge_stop
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Volume-Confirmed Flag/Pennant Breakout Filters False Signals

## Discovery Summary

Flag/pennant patterns (N043) require a low-volume pause followed by a high-volume trend resumption. R082 says valid breakouts must have heavy volume, and N013 adds that light-volume breakouts are suspect, especially if followed by a heavy-volume decline. Applying these volume rules to flag/pennant patterns creates a specific filter: a continuation signal is only trustworthy when the breakout volume expands, while a light-volume breakout with a heavy-volume reversal should be treated as false.

## Trading Implication

Do not act on a flag/pennant breakout unless volume expands; if a light-volume breakout is followed by a heavy-volume decline, exit or tighten stops rather than expecting continuation.

## Supporting Notes

- [[N043-flag-and-pennant-summary-characteristics]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[N013-volume-as-a-filter-for-false-breakouts]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[INS-2026-09-03-volume-confirmed-flag-and-pennant-breakout-filter|Volume-Confirmed Flag and Pennant Breakout Filter]]
