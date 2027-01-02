---
type: insight
date: 2027-01-01
actionability: 4
connection_type: adds_condition
domains: [concepts, indicators, patterns, trading_rules]
sources: ["C149-rsi-vs-stochastics-volatility-comparison", "N165-relative-strength-index-rsi-overboughtoversold-levels", "R177-filtered-candle-patterns-oscillator-alternatives"]
seed_id: reversal_pattern_oscillator
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Confirm Reversal Patterns with RSI Extremes, Plus Stochastics

## Discovery Summary

R177 states any oscillator can filter candle patterns, but only if it is in its presignal overbought/oversold zone. N165 defines that zone for RSI as above 70 or below 30. C149 adds that RSI is less volatile than stochastics and reaches extremes less frequently, so an RSI 70/30 filter is inherently more selective than a Stochastics %D filter; the strongest confirmation comes when both RSI and stochastics are simultaneously extreme. Therefore, the best oscillator readings to confirm a candle reversal are RSI at 70/30—and preferably with stochastics also in the same extreme zone.

## Trading Implication

When a candle reversal pattern appears, require RSI >70 for bearish reversals or RSI <30 for bullish reversals before acting; for higher-quality trades, also confirm that Stochastics is in the same overbought/oversold zone.

## Supporting Notes

- [[C149-rsi-vs-stochastics-volatility-comparison]]
- [[N165-relative-strength-index-rsi-overboughtoversold-levels]]
- [[R177-filtered-candle-patterns-oscillator-alternatives]]

## Connection Type

**adds_condition** — Actionability score: 4/5
