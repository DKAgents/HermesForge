---
type: insight
date: 2026-12-09
actionability: 4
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
# Gap and Role-Reversal Stops Set Position Size

## Discovery Summary

C065-previous-support-as-future-resistance-in-downtrend (Murphy p.83) identifies violated support as a resistance ceiling on bounces, while EN069-price-gaps-as-support-and-resistance-for-timing provides the matching rule: after an upmove, gaps act as support with stops below, and in a bear move, rallies into gap resistance are sold with stops above. Both Murphy rules define precise support/resistance boundaries and the protective stop distance from those boundaries. That stop distance is the unit of risk that determines position size, making both S/R concepts directly actionable for sizing trades.

## Trading Implication

In a downtrend, short rallies into former support now acting as resistance, with stops above that level; in an uptrend, buy dips into underlying gap support, with stops below the gap. Size each position from the distance between entry and stop so the stop distance equals the predetermined account risk per trade.

## Supporting Notes

- [[C065-previous-support-as-future-resistance-in-downtrend]]
- [[EN069-price-gaps-as-support-and-resistance-for-timing]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5
