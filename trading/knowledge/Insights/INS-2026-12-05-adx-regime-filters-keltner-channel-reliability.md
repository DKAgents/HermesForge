---
type: insight
date: 2026-12-05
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
# ADX regime filters Keltner Channel reliability

## Discovery Summary

E036 states that when ADX is rising (trending market), moving average-based indicators are preferred; when falling, oscillators are preferred. Keltner Channels are built on an exponential moving average and ATR (N190), making them a moving average-based indicator. Thus, ADX regime directly determines whether Keltner Channel signals (e.g., breakouts or pullbacks) are reliable. The secondary trend retracement range (C050) provides a complementary guideline for expected pullback depths (33-66%) within a primary trend, which can be used to time entries on retracements when ADX confirms a trending regime.

## Trading Implication

Use Keltner Channel signals only when ADX is rising; when ADX is falling, rely on oscillators instead. Within an ADX-confirmed uptrend, use the 33-66% retracement range (especially 50%) to anticipate pullback entries near the Keltner middle band.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[C050-secondary-trend-retracement-range|Secondary Trend Retracement Range]]
