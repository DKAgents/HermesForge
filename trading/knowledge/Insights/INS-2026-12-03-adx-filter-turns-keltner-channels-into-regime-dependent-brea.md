---
type: insight
date: 2026-12-03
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
# ADX filter turns Keltner Channels into regime-dependent breakout tool

## Discovery Summary

E036 (ADX-Based Indicator Selection) turns Keltner Channels (N190) into a regime-dependent tool: Keltner is an MA/ATR trend indicator, so its breakouts and band reactions are only meaningful when ADX is rising; when ADX falls, the price action is rangebound and Keltner signals should be ignored in favor of oscillators. C050 (Secondary Trend Retracement Range) supplies the missing entry structure: in an ADX-rising primary trend, wait for a 1/3–2/3 (typically 50%) retracement of the prior move, then use Keltner's EMA/bands to time the resumption. The link is non-obvious because ADX is not just a trend-strength meter; it is a filter that activates or suppresses the entire MA/breakout trading class.

## Trading Implication

Only act on Keltner breakouts or EMA-band pullback entries while ADX is rising; if ADX is flat/falling, stand aside or switch to oscillators. When ADX is rising, prefer entries in the 1/3–2/3 retracement zone, with ~50% as the typical rotation point.

## Supporting Notes

- [[N190-keltner-channels]]
- [[C050-secondary-trend-retracement-range]]
- [[E036-adx-based-indicator-selection]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[C050-secondary-trend-retracement-range|Secondary Trend Retracement Range]]
