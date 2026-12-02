---
type: insight
date: 2026-12-01
actionability: 5
connection_type: confirms_risk_rule
domains: [concepts, risk_guidelines, rules]
sources: ["C065-previous-support-as-future-resistance-in-downtrend", "EN069-price-gaps-as-support-and-resistance-for-timing"]
seed_id: support_stop_sizing
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# S/R Levels Set Stops, Stops Set Position Size

## Discovery Summary

C065 shows violated support becomes resistance in downtrends, and EN069 shows gaps act as support/resistance for entries. Both Murphy rules provide concrete price levels for placing protective stops. The distance from entry to these levels defines per-unit risk, which then determines position size in a fixed-risk model.

## Trading Implication

Before entering, identify the relevant S/R level (e.g., prior support turned resistance or gap edge). Set the stop just beyond it, then size the position so that the stop distance times position size equals the predetermined account risk.

## Supporting Notes

- [[C065-previous-support-as-future-resistance-in-downtrend]]
- [[EN069-price-gaps-as-support-and-resistance-for-timing]]

## Connection Type

**confirms_risk_rule** — Actionability score: 5/5
