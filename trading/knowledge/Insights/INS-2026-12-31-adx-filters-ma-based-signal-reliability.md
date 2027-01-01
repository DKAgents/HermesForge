---
type: insight
date: 2026-12-31
actionability: 4
connection_type: creates_filter
domains: [concepts, edge-conditions, indicators]
sources: ["N190-keltner-channels", "C050-secondary-trend-retracement-range", "E036-adx-based-indicator-selection"]
seed_id: ma_crossover_adx_regime
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# ADX Filters MA-Based Signal Reliability

## Discovery Summary

E036 ADX-Based Indicator Selection states that rising ADX indicates a trending market, favoring moving average-based indicators like Keltner Channels (N190). This creates a filter: MA-based signals (e.g., Keltner channel breaks or MA crossovers) are only reliable when ADX is rising; when ADX falls, oscillators are preferred. The secondary trend retracement range (C050) provides context for profit targets, but its applicability depends on confirming the trend via ADX.

## Trading Implication

Traders should only act on Keltner Channel or MA crossover signals when ADX is rising, and switch to oscillators when ADX falls. Use 50% retracement levels as targets only within ADX-confirmed trends.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5
