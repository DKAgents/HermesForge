---
type: insight
date: 2026-12-23
actionability: 4
connection_type: adds_condition
domains: [concepts, indicators, patterns]
sources: ["C149-rsi-vs-stochastics-volatility-comparison", "N165-relative-strength-index-rsi-overboughtoversold-levels", "R177-filtered-candle-patterns-oscillator-alternatives"]
seed_id: reversal_pattern_oscillator
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# RSI-Stochastics Confirmation for Candle Patterns

## Discovery Summary

C149 explains that RSI is less volatile and reaches extremes less often than stochastics, and that the best signals occur when both oscillators are simultaneously overbought or oversold. R177 states that any oscillator can filter candle patterns, but the oscillator must be in its presignal (overbought/oversold) area for a reversal pattern to be valid. Combining these, a candle reversal pattern should be confirmed only when both RSI (using the 70/30 thresholds from N165) and stochastics are simultaneously in extreme territory. This dual-condition filter leverages the rarity of RSI extremes to reduce false signals from candle patterns alone.

## Trading Implication

When a bullish or bearish reversal candle pattern appears, do not act unless both RSI (above 70 or below 30) and stochastics are in their overbought/oversold zones at the same time. This adds a stricter confirmation step, improving signal reliability.

## Supporting Notes

- [[C149-rsi-vs-stochastics-volatility-comparison]]
- [[N165-relative-strength-index-rsi-overboughtoversold-levels]]
- [[R177-filtered-candle-patterns-oscillator-alternatives]]

## Connection Type

**adds_condition** — Actionability score: 4/5

## Related Notes
- [[N084-bearish-reversal-candle-pattern-library|Bearish Reversal Candle Pattern Library]]
