---
type: insight
date: 2026-12-03
actionability: 4
connection_type: confirms_risk_rule
domains: [entry_timing, position_sizing, price_gaps, risk_management, support_resistance]
sources: ["C065-previous-support-as-future-resistance-in-downtrend", "EN069-price-gaps-as-support-and-resistance-for-timing"]
seed_id: support_stop_sizing
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# S/R Flips and Gaps Set Stops for Position Sizing

## Discovery Summary

C065 shows that violated support becomes resistance in a downtrend, providing a defined short entry on a bounce. EN069 independently shows that price gaps act as support/resistance for timing, with explicit protective stop placement beyond the gap. Both rules therefore identify concrete levels that determine stop distance, which per the seed question directly sets position size for a fixed risk per trade.

## Trading Implication

When entering at a prior support-turned-resistance level or a gap in the direction of the trend, place the protective stop just beyond that level and size the position so the total dollar risk equals your predefined account risk per trade.

## Supporting Notes

- [[C065-previous-support-as-future-resistance-in-downtrend]]
- [[EN069-price-gaps-as-support-and-resistance-for-timing]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5

## Related Notes
- [[C334-resistance-level|Resistance Level]]
