---
type: insight
date: 2026-11-30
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
# ADX Filter Turns Keltner Channels into Trend-Following Entries

## Discovery Summary

E036 ADX-Based Indicator Selection says MA-based indicators are preferred when ADX is rising, and Keltner Channels are MA-based envelopes built on an EMA and ATR. Therefore ADX acts as a regime filter: Keltner breakout signals should be trusted mainly in rising-ADX trending conditions. C050 Secondary Trend Retracement Range adds that secondary corrections retrace one-third to two-thirds of the prior move, often near 50%, so pullbacks into Keltner support/resistance during an ADX-rising trend become higher-probability entry zones.

## Trading Implication

Take Keltner Channel breakout or pullback entries only when ADX is rising; when ADX is falling, treat Keltner signals as unreliable and favor oscillators. In rising-ADX trends, use the expected 1/3–2/3 retracement to the Keltner band or EMA as the entry trigger in the primary trend direction.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[C050-secondary-trend-retracement-range|Secondary Trend Retracement Range]]
