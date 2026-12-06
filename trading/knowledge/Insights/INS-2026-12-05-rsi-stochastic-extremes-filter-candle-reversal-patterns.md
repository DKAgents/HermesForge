---
type: insight
date: 2026-12-05
actionability: 4
connection_type: adds_condition
domains: [concepts, indicators, patterns, trading rules]
sources: ["C149-rsi-vs-stochastics-volatility-comparison", "N165-relative-strength-index-rsi-overboughtoversold-levels", "R177-filtered-candle-patterns-oscillator-alternatives"]
seed_id: reversal_pattern_oscillator
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# RSI-Stochastic Extremes Filter Candle Reversal Patterns

## Discovery Summary

R177 states that any oscillator can filter candle patterns, but the oscillator must be in its presignal overbought/oversold area. N165 identifies RSI's concrete 70/30 thresholds, while C149 notes RSI reaches extremes less often than stochastics and that the best signals occur when both oscillators are simultaneously overbought/oversold. This gives a specific confirmation rule: candle reversal patterns become valid when RSI is beyond 70 or below 30, and are strongest when stochastics is in the same extreme zone at the same time.

## Trading Implication

Before acting on a candle reversal pattern, require RSI above 70 for bearish signals or below 30 for bullish signals, and wait for stochastics to be similarly overbought/oversold to confirm the highest-quality reversal.

## Supporting Notes

- [[C149-rsi-vs-stochastics-volatility-comparison]]
- [[N165-relative-strength-index-rsi-overboughtoversold-levels]]
- [[R177-filtered-candle-patterns-oscillator-alternatives]]

## Connection Type

**adds_condition** — Actionability score: 4/5
