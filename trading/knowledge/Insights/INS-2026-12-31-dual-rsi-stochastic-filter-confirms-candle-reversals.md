---
type: insight
date: 2026-12-31
actionability: 4
connection_type: creates_filter
domains: [RSI, candlestick patterns, oscillator indicators, stochastics, trading filters]
sources: ["C149-rsi-vs-stochastics-volatility-comparison", "N165-relative-strength-index-rsi-overboughtoversold-levels", "R177-filtered-candle-patterns-oscillator-alternatives"]
seed_id: reversal_pattern_oscillator
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Dual RSI-Stochastic Filter Confirms Candle Reversals

## Discovery Summary

R177 says any oscillator, including RSI, can filter candle patterns only when it is already in its overbought/oversold presignal zone. N165 defines RSI's 70/30 thresholds and notes divergences at those levels warn of reversals. C149 further states RSI is less volatile and reaches extremes less often than stochastics, and the strongest confirmations occur when both RSI and stochastics are simultaneously in overbought or oversold territory. Therefore, combining R177's filtering rule with C149's dual-oscillator condition gives a more selective reversal-pattern confirmation than using a single oscillator alone.

## Trading Implication

Before acting on a bullish or bearish candlestick reversal pattern, require RSI beyond 70/30 and stochastics in the same overbought/oversold zone; this raises the reliability of the pattern signal.

## Supporting Notes

- [[C149-rsi-vs-stochastics-volatility-comparison]]
- [[N165-relative-strength-index-rsi-overboughtoversold-levels]]
- [[R177-filtered-candle-patterns-oscillator-alternatives]]

## Connection Type

**creates_filter** — Actionability score: 4/5
