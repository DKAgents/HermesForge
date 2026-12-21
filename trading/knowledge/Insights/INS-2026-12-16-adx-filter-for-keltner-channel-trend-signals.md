---
type: insight
date: 2026-12-16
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
# ADX Filter for Keltner Channel Trend Signals

## Discovery Summary

ADX-Based Indicator Selection states that moving-average-based indicators are preferred when ADX is rising, and Keltner Channels are built on an EMA with ATR-based bands, making them a moving-average-based trend indicator. Therefore, ADX can act as a regime filter: only Keltner Channel breakout or pullback signals should be traded when ADX is rising, indicating a trending market. In a confirmed trend, the Secondary Trend Retracement Range (Dow's one-third to two-thirds retracement, ~50%) provides a target zone for entries on pullbacks within the Keltner Channel.

## Trading Implication

Traders should check ADX direction before acting on Keltner Channel signals: take breakouts or pullback entries only when ADX is rising, and fall back on oscillators when ADX is falling. Use Dow retracement levels (33%-67%) as target or entry zones for pullbacks in the direction of the primary trend.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[C050-secondary-trend-retracement-range|Secondary Trend Retracement Range]]
