---
type: insight
date: 2026-12-30
actionability: 4
connection_type: creates_filter
domains: [candlestick_patterns, indicators, oscillator_filtering, trading_rules]
sources: ["C149-rsi-vs-stochastics-volatility-comparison", "N165-relative-strength-index-rsi-overboughtoversold-levels", "R177-filtered-candle-patterns-oscillator-alternatives"]
seed_id: reversal_pattern_oscillator
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# RSI extremes best filter for candle reversal patterns

## Discovery Summary

R177-filtered-candle-patterns-oscillator-alternatives states that any oscillator can filter candle reversal patterns, but the oscillator must be in its presignal overbought/oversold area first. N165-relative-strength-index-rsi-overboughtoversold-levels defines that area as RSI above 70 or below 30. C149-rsi-vs-stochastics-volatility-comparison adds that RSI reaches extremes less frequently than stochastics, making an RSI extreme a more selective and higher-quality confirmation. Combining these, the strongest candle-pattern confirmation is RSI in its 70/30 extreme, ideally with Stochastics simultaneously in the same territory.

## Trading Implication

Before taking a bearish reversal candlestick, require RSI above 70; before a bullish reversal candlestick, require RSI below 30. Add a simultaneous Stochastics overbought/oversold reading for extra confirmation and fewer false signals.

## Supporting Notes

- [[C149-rsi-vs-stochastics-volatility-comparison]]
- [[N165-relative-strength-index-rsi-overboughtoversold-levels]]
- [[R177-filtered-candle-patterns-oscillator-alternatives]]

## Connection Type

**creates_filter** — Actionability score: 4/5
