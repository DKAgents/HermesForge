---
type: insight
date: 2026-12-17
actionability: 4
connection_type: confirms_risk_rule
domains: [concepts, risk management, rules]
sources: ["C065-previous-support-as-future-resistance-in-downtrend", "EN069-price-gaps-as-support-and-resistance-for-timing"]
seed_id: support_stop_sizing
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# S/R Levels Determine Stops and Position Size

## Discovery Summary

C065 explains that violated support becomes resistance in downtrends, while EN069 states that price gaps act as support after upmoves and resistance after downmoves. Both rules provide concrete price levels for stop placement: below gap support or above violated support. Since stop distance directly determines position size under fixed-risk sizing, these Murphy rules give traders specific inputs to calculate trade size.

## Trading Implication

When entering trades, place stops just beyond the identified S/R level (e.g., below the gap in an uptrend, above the violated support in a downtrend) and size positions so that the stop distance equals the predetermined risk amount per trade.

## Supporting Notes

- [[C065-previous-support-as-future-resistance-in-downtrend]]
- [[EN069-price-gaps-as-support-and-resistance-for-timing]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5
