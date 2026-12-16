---
type: insight
date: 2026-12-15
actionability: 4
connection_type: adds_condition
domains: [concepts, edge-conditions, indicators]
sources: ["N190-keltner-channels", "C050-secondary-trend-retracement-range", "E036-adx-based-indicator-selection"]
seed_id: ma_crossover_adx_regime
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# ADX Filters Keltner Pullback Entries in Trending Markets

## Discovery Summary

Keltner Channels (N190) use an EMA and ATR to define volatility envelopes, which are most effective in trending markets per E036's guidance to prefer moving-average-based indicators when ADX is rising. Dow's secondary retracement range (C050) states corrections typically retrace 1/3 to 2/3 of the prior move. When ADX confirms a trending regime, a pullback to the Keltner Channel middle band (EMA) or lower band within that 1/3–2/3 retracement zone provides a confluence for a high-probability entry in the direction of the primary trend.

## Trading Implication

In a rising ADX regime, wait for price to pull back to the Keltner Channel middle or lower band while also being within the 1/3–2/3 retracement of the prior impulse, then enter with the trend. Avoid Keltner-based signals when ADX is falling.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**adds_condition** — Actionability score: 4/5
