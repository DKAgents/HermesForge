---
type: insight
date: 2026-12-11
actionability: 4
connection_type: creates_filter
domains: [concepts, risk_guidelines, support_resistance, trading_rules]
sources: ["C065-previous-support-as-future-resistance-in-downtrend", "EN069-price-gaps-as-support-and-resistance-for-timing"]
seed_id: support_stop_sizing
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Old support plus gap confluence sets short stop distance

## Discovery Summary

C065 (Murphy, p.83) says violated support becomes resistance in downtrends, while EN069 says bear-market rallies to a gap's lower edge are short entries with a stop above the gap. When a rally reaches both a prior support level and the lower edge of a gap, the two S/R frameworks converge on the same zone, giving a more precise short entry and an objective stop level. This stop distance then drives position sizing.

## Trading Implication

In a downtrend, short rallies only when price reaches a former support level that also aligns with a gap's lower edge, with a protective stop above the combined resistance zone. Size the position from that defined stop distance.

## Supporting Notes

- [[C065-previous-support-as-future-resistance-in-downtrend]]
- [[EN069-price-gaps-as-support-and-resistance-for-timing]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[C336-support-level|Support Level]]
