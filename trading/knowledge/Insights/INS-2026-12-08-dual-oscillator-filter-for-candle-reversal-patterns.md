---
type: insight
date: 2026-12-08
actionability: 4
connection_type: creates_filter
domains: [concepts, indicators, rules]
sources: ["C149-rsi-vs-stochastics-volatility-comparison", "N165-relative-strength-index-rsi-overboughtoversold-levels", "R177-filtered-candle-patterns-oscillator-alternatives"]
seed_id: reversal_pattern_oscillator
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Dual Oscillator Filter for Candle Reversal Patterns

## Discovery Summary

C149 explains that RSI is less volatile than stochastics and that the best signals occur when both oscillators are simultaneously overbought or oversold. N165 provides specific RSI thresholds (above 70, below 30) and notes divergence warnings. R177 states that any oscillator can filter candle patterns, but only if the oscillator is in its presignal (overbought/oversold) area. Combining these insights, a reversal candle pattern is most reliable when both RSI and stochastics are in their respective overbought/oversold zones, as this dual confirmation leverages their differing volatility to filter out weaker signals.

## Trading Implication

Before acting on a bullish reversal candle pattern, require both RSI below 30 and stochastics in oversold territory; for bearish patterns, require both above 70 and stochastics overbought. This reduces false signals and improves confidence in the reversal.

## Supporting Notes

- [[C149-rsi-vs-stochastics-volatility-comparison]]
- [[N165-relative-strength-index-rsi-overboughtoversold-levels]]
- [[R177-filtered-candle-patterns-oscillator-alternatives]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[N083-bullish-reversal-candle-pattern-library|Bullish Reversal Candle Pattern Library]]
