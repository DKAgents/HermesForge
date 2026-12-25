---
type: insight
date: 2026-12-24
actionability: 4
connection_type: confirms_risk_rule
domains: [position_sizing, price_gaps, risk_management, support_resistance]
sources: ["C065-previous-support-as-future-resistance-in-downtrend", "EN069-price-gaps-as-support-and-resistance-for-timing"]
seed_id: support_stop_sizing
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Violated support/gaps set stops enabling position sizing

## Discovery Summary

Both C065 and EN069 identify concrete price levels where support/resistance roles define trade invalidation: violated support becomes resistance in downtrends (Murphy p.83), and gaps act as support/resistance for entries with stops beyond the gap. These levels give an objective stop distance, which, combined with a fixed risk budget, determines position size. This turns Murphy's S/R rules into a mechanical risk-sizing framework on both long and short sides.

## Trading Implication

Use the identified S/R level to place stops—above former support in downtrend shorts and beyond the gap on gap plays—then divide risk budget by stop distance to set position size.

## Supporting Notes

- [[C065-previous-support-as-future-resistance-in-downtrend]]
- [[EN069-price-gaps-as-support-and-resistance-for-timing]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5
