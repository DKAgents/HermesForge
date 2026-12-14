---
type: insight
date: 2026-12-13
actionability: 4
connection_type: creates_filter
domains: [concepts, patterns, trading rules]
sources: ["N150-price-gaps-types", "R082-breakouts-must-be-accompanied-by-heavy-volume", "C328-gaps"]
seed_id: gap_continuation_volume
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Volume filters gap types: chase breakaways, fade exhaustion

## Discovery Summary

R082-breakouts-must-be-accompanied-by-heavy-volume supplies the missing validity filter for the gap taxonomy in N150-price-gaps-types and C328-gaps: a breakaway gap that starts a new trend should only be chased if volume expands at the gap. Without that volume surge, the gap is more likely a common gap or early exhaustion signal. Exhaustion gaps, especially after a long trend, should be faded rather than chased even if they occur on heavy volume.

## Trading Implication

Before trading a gap, check whether volume is expanding: heavy volume supports a breakaway/continuation trade, while a low-volume gap or a late-trend high-volume gap should be treated as a fade/exit signal.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[INS-2026-11-14-volume-filters-gap-type-chase-breakaway-fade-exhaustion|Volume filters gap type: chase breakaway, fade exhaustion]]
