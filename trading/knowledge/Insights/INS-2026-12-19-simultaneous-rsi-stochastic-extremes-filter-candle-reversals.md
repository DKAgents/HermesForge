---
type: insight
date: 2026-12-19
actionability: 4
connection_type: adds_condition
domains: [candlestick patterns, oscillator indicators, technical analysis concepts, trading rules]
sources: ["C149-rsi-vs-stochastics-volatility-comparison", "N165-relative-strength-index-rsi-overboughtoversold-levels", "R177-filtered-candle-patterns-oscillator-alternatives"]
seed_id: reversal_pattern_oscillator
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Simultaneous RSI/Stochastic Extremes Filter Candle Reversals

## Discovery Summary

R177 allows any oscillator to filter candle reversal patterns, requiring the oscillator to be in its presignal overbought/oversold area before the pattern is valid. N165 defines RSI's presignal area as above 70 or below 30, with divergences warning of possible reversals. C149 adds that RSI is less volatile than stochastics, so requiring both RSI and stochastics to be in overbought/oversold simultaneously provides the strongest confirmation. This converts a single-oscillator filter into a stricter, higher-conviction two-oscillator confirmation rule.

## Trading Implication

When a candlestick reversal pattern appears, do not act unless both RSI (above 70 or below 30) and stochastics are simultaneously in the same extreme zone; this filters out weaker reversal signals.

## Supporting Notes

- [[C149-rsi-vs-stochastics-volatility-comparison]]
- [[N165-relative-strength-index-rsi-overboughtoversold-levels]]
- [[R177-filtered-candle-patterns-oscillator-alternatives]]

## Connection Type

**adds_condition** — Actionability score: 4/5
