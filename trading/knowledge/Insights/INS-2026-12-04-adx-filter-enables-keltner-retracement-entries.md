---
type: insight
date: 2026-12-04
actionability: 4
connection_type: creates_filter
domains: [edge-conditions, indicators, trend-retracement-concepts]
sources: ["N190-keltner-channels", "C050-secondary-trend-retracement-range", "E036-adx-based-indicator-selection"]
seed_id: ma_crossover_adx_regime
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# ADX Filter Enables Keltner Retracement Entries

## Discovery Summary

E036 ADX-Based Indicator Selection states that when ADX is rising, moving-average-based indicators are preferred, which validates Keltner Channels since they are built on an EMA and ATR. C050 Secondary Trend Retracement Range quantifies typical 1/3-to-2/3 pullbacks within the primary trend. Together, a rising ADX filters for trending conditions where Keltner Channels are actionable, while the retracement range defines the likely depth of pullbacks where those channels become relevant.

## Trading Implication

Only trade Keltner Channel signals when ADX is rising, and in an uptrend treat the lower band as a potential entry zone coinciding with a 1/3-to-2/3 retracement. When ADX is falling, switch to oscillators and avoid Keltner-based trend entries.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[C050-secondary-trend-retracement-range|Secondary Trend Retracement Range]]
