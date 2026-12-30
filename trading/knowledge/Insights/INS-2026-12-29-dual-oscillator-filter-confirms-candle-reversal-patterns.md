---
type: insight
date: 2026-12-29
actionability: 4
connection_type: creates_filter
domains: [concepts, indicators, patterns, trading_rules]
sources: ["C149-rsi-vs-stochastics-volatility-comparison", "N165-relative-strength-index-rsi-overboughtoversold-levels", "R177-filtered-candle-patterns-oscillator-alternatives"]
seed_id: reversal_pattern_oscillator
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Dual oscillator filter confirms candle reversal patterns

## Discovery Summary

R177 states any oscillator can filter candle patterns, but only if it is in its presignal overbought/oversold zone. C149 adds that the best signals occur when RSI and Stochastics are simultaneously in overbought or oversold territory, and RSI is less volatile, making its extremes more meaningful. N165 supplies concrete RSI thresholds of 70 and 30. Together, these notes create a stricter, more selective filter: a candle reversal pattern is only valid when both RSI and Stochastics are in extreme territory at the same time.

## Trading Implication

Traders should wait for simultaneous RSI and Stochastics overbought/oversold readings before acting on a candle reversal pattern, rather than relying on a single oscillator filter. This should reduce false reversal signals by combining RSI's rarer extremes with Stochastics' faster confirmation.

## Supporting Notes

- [[C149-rsi-vs-stochastics-volatility-comparison]]
- [[N165-relative-strength-index-rsi-overboughtoversold-levels]]
- [[R177-filtered-candle-patterns-oscillator-alternatives]]

## Connection Type

**creates_filter** — Actionability score: 4/5
