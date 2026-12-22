---
type: insight
date: 2026-12-21
actionability: 4
connection_type: adds_condition
domains: [concepts, patterns, rules]
sources: ["N150-price-gaps-types", "R082-breakouts-must-be-accompanied-by-heavy-volume", "C328-gaps"]
seed_id: gap_continuation_volume
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Volume Validates Breakaway Gaps vs Common Gaps

## Discovery Summary

C328-gaps and N150-price-gaps-types classify gaps but do not specify volume behavior that distinguishes a real breakaway from a common or exhaustion gap. R082-breakouts-must-be-accompanied-by-heavy-volume supplies that missing filter: all pattern breakouts, including gap breakouts, are only valid with heavier trading activity. Thus, a gap alone is an incomplete signal; volume is the condition that confirms whether to trade it as a trend-starting breakaway gap.

## Trading Implication

Do not chase a gap until volume expands noticeably; if a gap forms on light volume, treat it as a common/indeterminate gap and stand aside or wait for a volume-confirmed follow-through.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 4/5
