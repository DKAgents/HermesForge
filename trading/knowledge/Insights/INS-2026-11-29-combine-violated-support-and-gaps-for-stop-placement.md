---
type: insight
date: 2026-11-29
actionability: 4
connection_type: adds_condition
domains: [concepts, risk management, rules]
sources: ["C065-previous-support-as-future-resistance-in-downtrend", "EN069-price-gaps-as-support-and-resistance-for-timing"]
seed_id: support_stop_sizing
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Combine violated support and gaps for stop placement

## Discovery Summary

C065 explains that in a downtrend, previous support becomes resistance on bounces, creating a ceiling for short entries. EN069 adds that gaps also act as support/resistance levels, and suggests selling into the gap with stops above. When a bounce reaches a zone where violated support (now resistance) coincides with a downward gap, that confluence strengthens the resistance level and provides a precise stop location above the combined zone. This directly links to position sizing because the stop distance is determined by the gap/resistance level, which then sets position size per risk rules.

## Trading Implication

In a downtrend, identify short entries at the confluence of former support (now resistance) and a price gap, placing protective stops just above the upper edge of the gap or the resistance level, whichever is higher, to define a clear risk for position sizing.

## Supporting Notes

- [[C065-previous-support-as-future-resistance-in-downtrend]]
- [[EN069-price-gaps-as-support-and-resistance-for-timing]]

## Connection Type

**adds_condition** — Actionability score: 4/5

## Related Notes
- [[C334-resistance-level|Resistance Level]]
