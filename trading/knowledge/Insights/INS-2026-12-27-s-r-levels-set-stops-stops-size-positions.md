---
type: insight
date: 2026-12-27
actionability: 4
connection_type: confirms_risk_rule
domains: [position_sizing, risk_management, stop_placement, support_resistance]
sources: ["C065-previous-support-as-future-resistance-in-downtrend", "EN069-price-gaps-as-support-and-resistance-for-timing"]
seed_id: support_stop_sizing
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# S/R levels set stops, stops size positions

## Discovery Summary

C065 (previous support as future resistance, Murphy p.83) and EN069 (price gaps as support/resistance) both identify objective, pre-defined price levels where stop-losses should logically be placed. The distance from entry to that stop, per standard risk-based position sizing, directly determines how many shares/contracts to trade. This ties two specific Murphy charting rules into a concrete execution parameter: the same S/R level that triggers the trade also dictates stop placement and therefore position size.

## Trading Implication

When shorting a bounce into former support (now resistance) or selling a rally to a gap, place the protective stop just beyond that level and size the position so that the stop distance equals a fixed risk amount (e.g., 1% of equity).

## Supporting Notes

- [[C065-previous-support-as-future-resistance-in-downtrend]]
- [[EN069-price-gaps-as-support-and-resistance-for-timing]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5
