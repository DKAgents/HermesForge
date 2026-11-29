---
type: insight
date: 2026-11-28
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
# Heavy Volume Differentiates Breakaway and Exhaustion Gaps

## Discovery Summary

N150-price-gaps-types defines breakaway gaps as start signals and exhaustion gaps as end signals, yet C328-gaps simply labels up gaps as strength. Applying R082-breakouts-must-be-accompanied-by-heavy-volume adds the missing discriminator: a gap is only a valid breakaway/breakout signal if volume expands with it. A volume-less gap should be treated as common/non-actionable, and a gap after an extended trend—especially one forming part of an island reversal—should be treated as potentially exhaustion until a heavy-volume opposite gap confirms reversal.

## Trading Implication

Do not chase gaps blindly; require a volume surge to classify a gap as a breakaway. After a trend extension, treat a gap as an exhaustion warning and wait for a heavy-volume gap in the opposite direction before trading the reversal.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 4/5
