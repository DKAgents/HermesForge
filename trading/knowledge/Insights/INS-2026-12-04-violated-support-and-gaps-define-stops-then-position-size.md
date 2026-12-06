---
type: insight
date: 2026-12-04
actionability: 4
connection_type: confirms_risk_rule
domains: [concepts, position_sizing, risk_guidelines, trading_rules]
sources: ["C065-previous-support-as-future-resistance-in-downtrend", "EN069-price-gaps-as-support-and-resistance-for-timing"]
seed_id: support_stop_sizing
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Violated Support and Gaps Define Stops, Then Position Size

## Discovery Summary

C065 states that in a downtrend, violated support becomes resistance on bounces (Murphy p.83). EN069 independently shows that gaps act as support/resistance and give precise entry levels with protective stops beyond them. Together, they confirm the risk guideline that support/resistance levels set stop distance, and stop distance then determines position size. A trader can use the overlap of previous support-turned-resistance and a downside gap edge as a high-quality short-entry zone.

## Trading Implication

In a downtrend following a downside gap below prior support, sell rallies into the old support or lower gap edge with a stop above that zone, and size the position from that stop distance. On the long side, after an upmove, buy dips into underlying gap support with a stop below it, applying the same position-sizing rule.

## Supporting Notes

- [[C065-previous-support-as-future-resistance-in-downtrend]]
- [[EN069-price-gaps-as-support-and-resistance-for-timing]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5

## Related Notes
- [[C334-resistance-level|Resistance Level]]
