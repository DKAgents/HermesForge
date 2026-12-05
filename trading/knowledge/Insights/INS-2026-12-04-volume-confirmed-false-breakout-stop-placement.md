---
type: insight
date: 2026-12-04
actionability: 4
connection_type: adds_condition
domains: [indicators, patterns, rules]
sources: ["N013-volume-as-a-filter-for-false-breakouts", "R052-filters-for-confirming-breakouts", "N028-bull-trap-false-upside-breakout"]
seed_id: breakout_volume_risk
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Volume-Confirmed False Breakout Stop Placement

## Discovery Summary

N013 and N028 both identify a false breakout when an upside breakout occurs on light volume and is followed by a decline on heavy volume. R052 adds that volume is a key filter for confirming breakouts, but also lists other filters (e.g., close beyond resistance) that can be used in conjunction. The actionable connection is to treat a light-volume breakout plus heavy-volume decline as a definitive signal to exit long positions and place tight stops, because the breakout is statistically likely to fail. This synthesizes the volume filter from N013, the bull trap pattern from N028, and the confirmation requirements from R052 into a specific exit rule.

## Trading Implication

When a breakout occurs on light volume and the subsequent pullback is on heavy volume, immediately tighten stops or exit longs, as this combination signals a high-probability bull trap rather than a valid breakout.

## Supporting Notes

- [[N013-volume-as-a-filter-for-false-breakouts]]
- [[R052-filters-for-confirming-breakouts]]
- [[N028-bull-trap-false-upside-breakout]]

## Connection Type

**adds_condition** — Actionability score: 4/5
