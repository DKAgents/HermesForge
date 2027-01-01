---
type: insight
date: 2026-12-31
actionability: 4
connection_type: reveals_sequence
domains: [indicators, patterns, risk_management, trading_rules]
sources: ["N013-volume-as-a-filter-for-false-breakouts", "R052-filters-for-confirming-breakouts", "N028-bull-trap-false-upside-breakout"]
seed_id: breakout_volume_risk
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Volume Sequence Flags False Breakouts and Sets Stops

## Discovery Summary

N013 and N028 both identify a negative sequence: an upside breakout on light volume followed by a decline on heavy volume marks a false breakout or bull trap. R052 reinforces this by listing volume as a reliability clue among confirming filters such as closes beyond resistance and percentage penetration. Together, these notes turn the volume filter into a stop-placement rule: treat the failure of a light-volume breakout as an exit signal, and require heavy volume on the breakout before trusting it as a valid entry.

## Trading Implication

A trader should avoid entering longs on light-volume breakouts, and if already long, use the light-volume breakout plus heavy-volume decline as the stop/exit trigger instead of waiting for a larger price move.

## Supporting Notes

- [[N013-volume-as-a-filter-for-false-breakouts]]
- [[R052-filters-for-confirming-breakouts]]
- [[N028-bull-trap-false-upside-breakout]]

## Connection Type

**reveals_sequence** — Actionability score: 4/5
