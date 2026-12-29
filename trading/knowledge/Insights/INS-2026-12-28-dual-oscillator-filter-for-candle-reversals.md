---
type: insight
date: 2026-12-28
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
# Dual Oscillator Filter for Candle Reversals

## Discovery Summary

R177 states that any oscillator can filter candle patterns, but only when it is in its presignal (overbought/oversold) zone. C149 adds that the strongest signals occur when both RSI and Stochastics are simultaneously in extreme territory. N165 provides concrete RSI thresholds (above 70, below 30). Combining these, a trader can require both RSI and Stochastics to be in their respective overbought/oversold zones before acting on a reversal candle pattern, thereby filtering out weaker signals.

## Trading Implication

Before trading a reversal candle pattern, confirm that both RSI and Stochastics are simultaneously in overbought (above 70 for RSI) or oversold (below 30) territory. This dual confirmation reduces false signals compared to using either oscillator alone.

## Supporting Notes

- [[C149-rsi-vs-stochastics-volatility-comparison]]
- [[N165-relative-strength-index-rsi-overboughtoversold-levels]]
- [[R177-filtered-candle-patterns-oscillator-alternatives]]

## Connection Type

**creates_filter** — Actionability score: 4/5
