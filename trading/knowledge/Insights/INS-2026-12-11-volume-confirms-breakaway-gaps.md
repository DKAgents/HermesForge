---
type: insight
date: 2026-12-11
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
# Volume Confirms Breakaway Gaps

## Discovery Summary

The 'Price Gaps Types' note identifies breakaway gaps as signaling the start of a new trend, while 'Breakouts Must Be Accompanied by Heavy Volume' (R082) states that all pattern breakouts need heavier trading activity to be valid. A breakaway gap is essentially a breakout, so it should be validated by a volume surge; otherwise it may be a common or exhaustion gap. Similarly, the 'Gaps' concept note reinforces that gaps are spaces with no trading, and their type matters for interpretation.

## Trading Implication

When a gap occurs at a support/resistance level, check for volume confirmation. Only treat it as a breakaway gap and trade in the gap's direction if volume is significantly above average; low volume gaps should be ignored or considered as common/exhaustion gaps.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 4/5

## Related Notes
- [[C334-resistance-level|Resistance Level]]
- [[N150-price-gaps-types|Price Gaps Types]]
