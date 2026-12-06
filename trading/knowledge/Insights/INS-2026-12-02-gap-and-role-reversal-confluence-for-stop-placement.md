---
type: insight
date: 2026-12-02
actionability: 4
connection_type: adds_condition
domains: [concepts, risk_management, rules]
sources: ["C065-previous-support-as-future-resistance-in-downtrend", "EN069-price-gaps-as-support-and-resistance-for-timing"]
seed_id: support_stop_sizing
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Gap and Role-Reversal Confluence for Stop Placement

## Discovery Summary

C065 establishes that in a downtrend, violated support becomes resistance, creating a ceiling on bounces. EN069 adds that gaps act as support/resistance levels, with specific entry and stop rules. When a previous support level coincides with a gap, the confluence strengthens the resistance zone, allowing a trader to sell into the gap's lower end with a stop above the gap—which is also above the former support. This directly determines stop distance, which then scales position size per risk guidelines.

## Trading Implication

In a downtrend, identify prior support levels that have been broken and check if a price gap exists near that level. Use the gap's lower end as the short entry trigger, place the stop above the gap (and thus above the old support), and size the position based on that stop distance to maintain consistent risk.

## Supporting Notes

- [[C065-previous-support-as-future-resistance-in-downtrend]]
- [[EN069-price-gaps-as-support-and-resistance-for-timing]]

## Connection Type

**adds_condition** — Actionability score: 4/5

## Related Notes
- [[INS-2026-11-05-gap-and-prior-support-levels-determine-stop-distance-and-siz|Gap and Prior Support Levels Determine Stop Distance and Size]]
- [[C336-support-level|Support Level]]
- [[C334-resistance-level|Resistance Level]]
