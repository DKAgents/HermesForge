---
type: insight
date: 2026-12-03
actionability: 4
connection_type: creates_filter
domains: [candlestick patterns, indicators, oscillator filtering, trading rules]
sources: ["C149-rsi-vs-stochastics-volatility-comparison", "N165-relative-strength-index-rsi-overboughtoversold-levels", "R177-filtered-candle-patterns-oscillator-alternatives"]
seed_id: reversal_pattern_oscillator
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Use RSI plus Stochastics to Confirm Candle Reversal Patterns

## Discovery Summary

R177 states that any oscillator can filter candle patterns, but the oscillator must already be in a presignal overbought/oversold zone before a reversal candle is valid. C149 adds that RSI is less volatile and hits extremes less often than stochastics, and that the strongest signals occur when both RSI and stochastics are simultaneously overbought/oversold. N165 provides concrete RSI thresholds of 70/30 for those zones. Together, this implies a specific multi-filter rule: require RSI >70 or <30 and preferably simultaneous stochastic confirmation before acting on a candle reversal pattern.

## Trading Implication

When a candle reversal pattern appears, do not take it unless RSI is already beyond 70 or below 30; raise conviction further if stochastics is in the same overbought/oversold zone because RSI's fewer but more meaningful extremes reduce false filters.

## Supporting Notes

- [[C149-rsi-vs-stochastics-volatility-comparison]]
- [[N165-relative-strength-index-rsi-overboughtoversold-levels]]
- [[R177-filtered-candle-patterns-oscillator-alternatives]]

## Connection Type

**creates_filter** — Actionability score: 4/5
