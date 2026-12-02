---
type: insight
date: 2026-12-01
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
# RSI Extremes as Reliable Candle Reversal Filters

## Discovery Summary

R177 states any oscillator can filter candle patterns but must be in its presignal (overbought/oversold) zone. C149 notes RSI is less volatile and reaches extremes less frequently than stochastics, making its extremes more meaningful. N165 defines RSI's overbought/oversold as >70 and <30 and mentions divergence warnings. Together, RSI's extreme readings are rarer and more significant, so using RSI (or RSI+stochastics agreement) as a filter for candle reversal patterns reduces false signals compared to stochastics alone.

## Trading Implication

Before acting on a candle reversal pattern, require RSI to be above 70 (for bearish) or below 30 (for bullish); optionally confirm with stochastics also in extreme territory to improve reliability.

## Supporting Notes

- [[C149-rsi-vs-stochastics-volatility-comparison]]
- [[N165-relative-strength-index-rsi-overboughtoversold-levels]]
- [[R177-filtered-candle-patterns-oscillator-alternatives]]

## Connection Type

**creates_filter** — Actionability score: 4/5
