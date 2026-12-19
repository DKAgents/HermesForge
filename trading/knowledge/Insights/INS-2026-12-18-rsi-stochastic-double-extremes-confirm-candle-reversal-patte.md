---
type: insight
date: 2026-12-18
actionability: 4
connection_type: creates_filter
domains: [candle patterns, concepts, indicators, trading rules]
sources: ["C149-rsi-vs-stochastics-volatility-comparison", "N165-relative-strength-index-rsi-overboughtoversold-levels", "R177-filtered-candle-patterns-oscillator-alternatives"]
seed_id: reversal_pattern_oscillator
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# RSI-Stochastic Double Extremes Confirm Candle Reversal Patterns

## Discovery Summary

R177 states that any oscillator can filter candle patterns, but it does not specify which oscillator reading is best. C149 explains that RSI is less volatile and reaches extremes less frequently than stochastics, and that the best signals occur when both oscillators are simultaneously overbought or oversold. N165 operationalizes RSI extremes as above 70 or below 30. Together, these notes create a high-quality filter: a candle reversal pattern is only valid when both RSI and stochastics are simultaneously in overbought/oversold territory.

## Trading Implication

Require both RSI above 70 or below 30 and stochastic in its overbought/oversold presignal area at the same time before acting on a candle reversal pattern. If only one oscillator confirms, treat the pattern as weaker and avoid taking the trade.

## Supporting Notes

- [[C149-rsi-vs-stochastics-volatility-comparison]]
- [[N165-relative-strength-index-rsi-overboughtoversold-levels]]
- [[R177-filtered-candle-patterns-oscillator-alternatives]]

## Connection Type

**creates_filter** — Actionability score: 4/5
