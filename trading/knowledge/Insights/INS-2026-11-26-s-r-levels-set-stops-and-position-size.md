---
type: insight
date: 2026-11-26
actionability: 5
connection_type: confirms_risk_rule
domains: [concepts, risk_guidelines, trading_rules]
sources: ["C065-previous-support-as-future-resistance-in-downtrend", "EN069-price-gaps-as-support-and-resistance-for-timing"]
seed_id: support_stop_sizing
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# S/R Levels Set Stops and Position Size

## Discovery Summary

C065 (previous support as resistance) and EN069 (gaps as S/R) both identify concrete price levels for stop placement. The distance from entry to these levels defines per-share risk, which according to the seed principle directly determines position size for a fixed account risk. This connects Murphy's S/R concepts to position sizing.

## Trading Implication

When entering at a gap or prior support level, place the protective stop just beyond that level and size the position so that stop distance times shares equals your predefined risk amount.

## Supporting Notes

- [[C065-previous-support-as-future-resistance-in-downtrend]]
- [[EN069-price-gaps-as-support-and-resistance-for-timing]]

## Connection Type

**confirms_risk_rule** — Actionability score: 5/5

## Related Notes
- [[C336-support-level|Support Level]]
