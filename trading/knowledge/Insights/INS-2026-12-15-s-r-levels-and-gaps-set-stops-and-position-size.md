---
type: insight
date: 2026-12-15
actionability: 4
connection_type: confirms_risk_rule
domains: [concepts, risk_management, trading_rules]
sources: ["C065-previous-support-as-future-resistance-in-downtrend", "EN069-price-gaps-as-support-and-resistance-for-timing"]
seed_id: support_stop_sizing
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# S/R levels and gaps set stops and position size

## Discovery Summary

C065 establishes that violated support becomes resistance in downtrends, while EN069 shows that price gaps also act as resistance levels for timing short entries. Both provide precise price levels above which protective stops should be placed. The seed question highlights that stop distance directly determines position size for a given risk, so combining these two Murphy-based rules gives a concrete method for both entry timing and risk quantification.

## Trading Implication

In a downtrend, short rallies into former support (now resistance) or into the lower edge of a downside gap, placing a stop just above that level. Use the distance from entry to stop to size the position so that the total risk per trade matches your predefined risk tolerance.

## Supporting Notes

- [[C065-previous-support-as-future-resistance-in-downtrend]]
- [[EN069-price-gaps-as-support-and-resistance-for-timing]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5

## Related Notes
- [[C334-resistance-level|Resistance Level]]
