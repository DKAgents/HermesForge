---
type: insight
date: 2026-12-30
actionability: 4
connection_type: adds_condition
domains: [indicators, patterns, rules]
sources: ["N043-flag-and-pennant-summary-characteristics", "R082-breakouts-must-be-accompanied-by-heavy-volume", "N013-volume-as-a-filter-for-false-breakouts"]
seed_id: vol_diverge_stop
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Volume-Divergence Breakout Signal: Tighten Stops

## Discovery Summary

N043 notes flags/pennants pause on light volume and must resume on heavy volume; R082 says a breakout is valid only if accompanied by heavy volume. N013 adds that a light-volume breakout followed by a heavy-volume decline is a false breakout. Therefore, when price breaks out from a consolidation pattern without volume confirmation and then drops on heavy volume, it violates the valid continuation template and should trigger protective action.

## Trading Implication

During a trend consolidation, do not treat a light-volume breakout as a continuation. If a subsequent decline occurs on heavy volume, tighten stops or exit instead of holding for the expected move.

## Supporting Notes

- [[N043-flag-and-pennant-summary-characteristics]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[N013-volume-as-a-filter-for-false-breakouts]]

## Connection Type

**adds_condition** — Actionability score: 4/5
