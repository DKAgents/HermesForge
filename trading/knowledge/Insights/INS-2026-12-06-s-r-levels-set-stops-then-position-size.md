---
type: insight
date: 2026-12-06
actionability: 4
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
# S/R Levels Set Stops, Then Position Size

## Discovery Summary

C065 shows that in a downtrend, prior support becomes resistance on bounces, while EN069 shows gaps act as support/resistance and require protective stops beyond them. Both are Murphy S/R rules that provide objective stop distances. The seed rule then applies: position size must be derived from that stop distance to keep risk constant. This links chart-based S/R identification directly to risk management.

## Trading Implication

When shorting a bounce at former support-turned-resistance or trading a gap, place the stop just beyond the level and size the position so that the stop distance equals the predefined risk per trade. This turns S/R levels into both entry triggers and position-sizing inputs.

## Supporting Notes

- [[C065-previous-support-as-future-resistance-in-downtrend]]
- [[EN069-price-gaps-as-support-and-resistance-for-timing]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5
