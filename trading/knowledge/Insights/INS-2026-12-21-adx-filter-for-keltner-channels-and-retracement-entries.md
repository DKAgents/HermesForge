---
type: insight
date: 2026-12-21
actionability: 3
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
# ADX filter for Keltner Channels and retracement entries

## Discovery Summary

E036-ADX-Based Indicator Selection states that a rising ADX favors moving-average-based indicators, which makes N190-Keltner Channels appropriate in trending regimes. C050-Secondary Trend Retracement Range adds that corrections in a primary trend typically retrace one-third to two-thirds of the prior move, often near 50%. Therefore, ADX can act as a regime filter: when ADX is rising, Keltner Channel trend/breakout signals become more reliable, and band tests that fall inside the retracement range can be treated as secondary pullbacks rather than reversals.

## Trading Implication

Take Keltner Channel signals only when ADX is rising, and consider entries on pullbacks into the Keltner band that retrace between one-third and two-thirds of the prior move. When ADX is falling, avoid Keltner trend signals and switch to oscillator-based tools.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 3/5

## Related Notes
- [[C050-secondary-trend-retracement-range|Secondary Trend Retracement Range]]
