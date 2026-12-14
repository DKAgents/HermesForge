---
type: insight
date: 2026-12-12
actionability: 4
connection_type: adds_condition
domains: [concepts, indicators, rules]
sources: ["C149-rsi-vs-stochastics-volatility-comparison", "N165-relative-strength-index-rsi-overboughtoversold-levels", "R177-filtered-candle-patterns-oscillator-alternatives"]
seed_id: reversal_pattern_oscillator
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# RSI+Stochastics double confirmation for reversal patterns

## Discovery Summary

C149 states that best signals occur when RSI and Stochastics are simultaneously overbought/oversold. R177 confirms that any oscillator can filter candle patterns, requiring the oscillator to be in its presignal area. Combining these, a reversal candle pattern should only be considered valid when both RSI (above 70/below 30 per N165) and Stochastics are in their respective extreme zones. This adds a stricter, two-oscillator confirmation condition.

## Trading Implication

Before acting on a bullish or bearish reversal candle pattern, verify that both RSI and Stochastics are in their overbought/oversold zones simultaneously; otherwise, skip the trade or wait for further confirmation.

## Supporting Notes

- [[C149-rsi-vs-stochastics-volatility-comparison]]
- [[N165-relative-strength-index-rsi-overboughtoversold-levels]]
- [[R177-filtered-candle-patterns-oscillator-alternatives]]

## Connection Type

**adds_condition** — Actionability score: 4/5

## Related Notes
- [[N084-bearish-reversal-candle-pattern-library|Bearish Reversal Candle Pattern Library]]
