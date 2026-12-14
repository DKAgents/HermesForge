---
type: insight
date: 2026-12-07
actionability: 4
connection_type: confirms_risk_rule
domains: [position_sizing, risk_management, support_and_resistance, trading_rules]
sources: ["C065-previous-support-as-future-resistance-in-downtrend", "EN069-price-gaps-as-support-and-resistance-for-timing"]
seed_id: support_stop_sizing
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# S/R Confluence Defines Stops and Position Size

## Discovery Summary

C065 shows that violated support becomes resistance in a downtrend, while EN069 shows that gaps act as support/resistance for timing entries with protective stops. Both provide concrete price levels for entries and stops. The seed insight connects these to position sizing: the stop distance set by these levels directly determines position size under fixed-risk rules. When prior support and a gap edge align, the confluence provides a well-defined level for stop placement, optimizing risk per trade.

## Trading Implication

In downtrends, short rallies into a prior support level that also coincides with a gap lower edge, placing a protective stop just above the confluence. This minimizes stop distance and thereby increases position size for the same capital at risk.

## Supporting Notes

- [[C065-previous-support-as-future-resistance-in-downtrend]]
- [[EN069-price-gaps-as-support-and-resistance-for-timing]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5

## Related Notes
- [[C336-support-level|Support Level]]
