---
type: insight
date: 2026-12-26
actionability: 4
connection_type: confirms_risk_rule
domains: [concepts, risk_management, rules]
sources: ["C065-previous-support-as-future-resistance-in-downtrend", "EN069-price-gaps-as-support-and-resistance-for-timing"]
seed_id: support_stop_sizing
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Combining role-reversed support and gaps for stop placement

## Discovery Summary

C065 establishes that violated support in a downtrend becomes resistance on subsequent bounces. EN069 independently identifies price gaps as support or resistance zones for timing entries. When a previously broken support level aligns with an upper gap edge in a downtrend, the confluence creates a stronger resistance zone. This supports the risk rule that stop distance is defined by the protective stop above that zone, which then determines position size.

## Trading Implication

In a downtrend, target rallies into zones where prior support (now resistance) coincides with an upper gap edge; place a short entry into that confluence and set the protective stop just above it, sizing the position from that stop distance.

## Supporting Notes

- [[C065-previous-support-as-future-resistance-in-downtrend]]
- [[EN069-price-gaps-as-support-and-resistance-for-timing]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5

## Related Notes
- [[C336-support-level|Support Level]]
