---
type: insight
date: 2026-11-30
actionability: 4
connection_type: adds_condition
domains: [indicators, patterns, rules]
sources: ["C149-rsi-vs-stochastics-volatility-comparison", "N165-relative-strength-index-rsi-overboughtoversold-levels", "R177-filtered-candle-patterns-oscillator-alternatives"]
seed_id: reversal_pattern_oscillator
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# RSI Extremes as Confirmation for Candle Reversals

## Discovery Summary

R177 states any oscillator can filter candle patterns, requiring the oscillator to be in its presignal overbought/oversold area. N165 defines RSI extremes as above 70 or below 30, with a warning of trend reversal when combined with divergence. C149 notes RSI is less volatile and reaches extremes less frequently than stochastics, so such extremes are stronger signals. Therefore, using RSI at 70/30 as a filter for candle reversal patterns provides a specific confirmation rule, and requiring stochastics also in extreme adds further conviction.

## Trading Implication

Only act on bearish reversal candle patterns when RSI is above 70 (or bullish when below 30), and optionally require stochastics also in overbought/oversold territory for higher probability trades.

## Supporting Notes

- [[C149-rsi-vs-stochastics-volatility-comparison]]
- [[N165-relative-strength-index-rsi-overboughtoversold-levels]]
- [[R177-filtered-candle-patterns-oscillator-alternatives]]

## Connection Type

**adds_condition** — Actionability score: 4/5

## Related Notes
- [[N084-bearish-reversal-candle-pattern-library|Bearish Reversal Candle Pattern Library]]
