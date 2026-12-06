---
type: insight
date: 2026-12-05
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
# Tighten stops on light-volume flag/pennant breakouts

## Discovery Summary

N043 establishes that valid flag/pennant continuations require a light-volume pause followed by a heavy-volume breakout. R082 confirms that a real breakout must be accompanied by heavy volume, while N013 warns that a light-volume breakout is suspect and that a subsequent heavy-volume decline after such a breakout is a negative combination. Thus, when a flag/pennant breaks out on light volume, the pattern's expected volume sequence is violated, so the move should be treated as a probable false breakout rather than a continuation.

## Trading Implication

In an established trend, if a flag/pennant resolves on light volume, tighten stops below the pattern's low rather than trailing them normally, and exit immediately if price then declines on heavy volume.

## Supporting Notes

- [[N043-flag-and-pennant-summary-characteristics]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[N013-volume-as-a-filter-for-false-breakouts]]

## Connection Type

**adds_condition** — Actionability score: 4/5
