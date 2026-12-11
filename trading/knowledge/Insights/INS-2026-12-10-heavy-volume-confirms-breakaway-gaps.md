---
type: insight
date: 2026-12-10
actionability: 4
connection_type: adds_condition
domains: [concepts, patterns, trading_rules]
sources: ["N150-price-gaps-types", "R082-breakouts-must-be-accompanied-by-heavy-volume", "C328-gaps"]
seed_id: gap_continuation_volume
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Heavy Volume Confirms Breakaway Gaps

## Discovery Summary

R082-breakouts-must-be-accompanied-by-heavy-volume provides the missing validation for the gap types described in N150-price-gaps-types and C328-gaps. Since a breakaway gap signals the start of a new trend, it is effectively a price-pattern breakout and therefore should be accompanied by heavier trading activity to be considered real. Without that volume condition, an up gap remains ambiguous and could be a common gap or a failed breakout rather than a valid trend-start signal.

## Trading Implication

Before treating an up gap as a breakaway/trend-start signal, require a visible volume surge; if volume does not expand, do not chase the gap and treat it as potentially non-actionable noise.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 4/5
