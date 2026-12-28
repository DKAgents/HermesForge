---
type: insight
date: 2026-12-22
actionability: 4
connection_type: creates_filter
domains: [concepts, indicators, trading rules]
sources: ["C149-rsi-vs-stochastics-volatility-comparison", "N165-relative-strength-index-rsi-overboughtoversold-levels", "R177-filtered-candle-patterns-oscillator-alternatives"]
seed_id: reversal_pattern_oscillator
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Dual RSI-Stochastic Filter for Candle Reversals

## Discovery Summary

R177 Filtered Candle Patterns — Oscillator Alternatives states that any oscillator can filter candle patterns, but the oscillator must be in its presignal area. N165 defines these areas for RSI as above 70 or below 30. C149 RSI vs. Stochastics Volatility Comparison adds that the best signals occur when RSI and Stochastics are simultaneously overbought or oversold. Therefore, combining these notes yields a specific rule: require both RSI and Stochastics to be in the same extreme zone before accepting a candle reversal pattern.

## Trading Implication

Traders should filter candle reversal patterns by requiring both RSI and Stochastics to be simultaneously overbought (for bearish reversals) or oversold (for bullish reversals), reducing false signals.

## Supporting Notes

- [[C149-rsi-vs-stochastics-volatility-comparison]]
- [[N165-relative-strength-index-rsi-overboughtoversold-levels]]
- [[R177-filtered-candle-patterns-oscillator-alternatives]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[C149-rsi-vs-stochastics-volatility-comparison|RSI vs. Stochastics Volatility Comparison]]
