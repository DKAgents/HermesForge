---
type: insight
date: 2026-12-15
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

The N150-price-gaps-types note classifies gaps into breakaway, runaway, and exhaustion, each with distinct trend implications. However, R082-breakouts-must-be-accompanied-by-heavy-volume states that all price pattern breakouts require heavy volume to be valid. Applying this rule to gaps, a breakaway gap signaling a new trend should only be trusted if accompanied by heavy volume; otherwise it may be a common gap. This adds a volume condition to gap interpretation, resolving ambiguity between common and meaningful gaps.

## Trading Implication

When a gap occurs, check volume: only treat a gap as a valid breakaway (and chase the trend) if volume is heavy; otherwise, ignore it as a common gap. This filters out false signals and improves trade timing.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 4/5
