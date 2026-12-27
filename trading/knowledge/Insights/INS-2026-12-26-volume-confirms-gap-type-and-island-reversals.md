---
type: insight
date: 2026-12-26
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
# Volume Confirms Gap Type and Island Reversals

## Discovery Summary

N150-price-gaps-types and C328-gaps classify gaps by trend location but do not specify how to validate them. R082-breakouts-must-be-accompanied-by-heavy-volume supplies the missing filter: a breakaway gap is only a real breakout if it occurs on heavy volume. This also applies to island reversals, where the second breakaway gap in the opposite direction needs a volume surge to confirm the reversal.

## Trading Implication

Do not chase a gap merely because it looks like a breakaway; require a volume expansion at the gap, and for island reversals require heavy volume on the confirming opposite gap. Treat low-volume gaps as common gaps and avoid acting on them.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 4/5
