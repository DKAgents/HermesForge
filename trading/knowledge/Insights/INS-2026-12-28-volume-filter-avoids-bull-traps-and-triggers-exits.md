---
type: insight
date: 2026-12-28
actionability: 4
connection_type: adds_condition
domains: [indicators, patterns, trading rules]
sources: ["N013-volume-as-a-filter-for-false-breakouts", "R052-filters-for-confirming-breakouts", "N028-bull-trap-false-upside-breakout"]
seed_id: breakout_volume_risk
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Volume Filter Avoids Bull Traps and Triggers Exits

## Discovery Summary

R052-filters-for-confirming-breakouts provides price-based confirmation filters, but N013-volume-as-a-filter-for-false-breakouts and N028-bull-trap-false-upside-breakout add a critical volume condition: a valid upside breakout needs heavy volume, while a light-volume breakout followed by a heavy-volume decline identifies a bull trap. This sequence can be used as an exit trigger after entering a breakout, not just as an entry filter. The negative volume combination turns the initial breakout signal into a failed trade and should override the price-only confirmation rules.

## Trading Implication

Require heavy volume on any breakout entry and, if already long, exit immediately when a light-volume breakout is followed by a heavy-volume decline; do not wait for a standard price stop once this false-breakout sequence appears.

## Supporting Notes

- [[N013-volume-as-a-filter-for-false-breakouts]]
- [[R052-filters-for-confirming-breakouts]]
- [[N028-bull-trap-false-upside-breakout]]

## Connection Type

**adds_condition** — Actionability score: 4/5
