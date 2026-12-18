---
type: insight
date: 2026-12-17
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
# Volume Confirms Breakaway Gaps, Not Exhaustion

## Discovery Summary

N150-price-gaps-types and C328-gaps both classify gaps as breakaway (new trend), runaway (measuring), and exhaustion (trend end). R082-breakouts-must-be-accompanied-by-heavy-volume states that all pattern breakouts require heavy volume for validity. Since breakaway gaps are breakout signals, they must be confirmed by volume; exhaustion gaps, however, are reversal signals and do not require volume confirmation. This distinction clarifies which gap types are actionable for chasing vs. fading.

## Trading Implication

When a gap occurs, identify its type: only chase breakaway gaps if accompanied by heavy volume; treat low-volume breakaway gaps as suspect. For exhaustion gaps, consider fading the trend regardless of volume, as they signal trend termination.

## Supporting Notes

- [[N150-price-gaps-types]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[C328-gaps]]

## Connection Type

**adds_condition** — Actionability score: 4/5
