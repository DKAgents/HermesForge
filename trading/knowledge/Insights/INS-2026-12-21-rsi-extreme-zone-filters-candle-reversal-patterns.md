---
type: insight
date: 2026-12-21
actionability: 4
connection_type: creates_filter
domains: [candle_patterns, indicators, oscillator_confirmation, trading_rules]
sources: ["C149-rsi-vs-stochastics-volatility-comparison", "N165-relative-strength-index-rsi-overboughtoversold-levels", "R177-filtered-candle-patterns-oscillator-alternatives"]
seed_id: reversal_pattern_oscillator
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# RSI Extreme Zone Filters Candle Reversal Patterns

## Discovery Summary

R177 says any oscillator can filter candle patterns, but the oscillator must be in its presignal overbought/oversold area before the reversal pattern is valid. C149 adds that RSI is less volatile and reaches extremes less frequently than stochastics, and that the best signals occur when both oscillators are simultaneously overbought or oversold. N165 defines RSI extremes as above 70 and below 30, and notes that divergence at these levels warns of trend reversal. Together, this creates a stricter, higher-conviction filter: require RSI in its 70/30 zone before a candle reversal pattern, and treat it as strongest when Stochastics confirms simultaneously.

## Trading Implication

Before acting on a bullish or bearish reversal candle pattern, require RSI to be below 30 or above 70 respectively; prefer setups where Stochastics is also in the same overbought/oversold zone and RSI shows divergence.

## Supporting Notes

- [[C149-rsi-vs-stochastics-volatility-comparison]]
- [[N165-relative-strength-index-rsi-overboughtoversold-levels]]
- [[R177-filtered-candle-patterns-oscillator-alternatives]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[N084-bearish-reversal-candle-pattern-library|Bearish Reversal Candle Pattern Library]]
