---
type: insight
date: 2026-12-07
actionability: 4
connection_type: adds_condition
domains: [concepts, indicators, rules]
sources: ["C149-rsi-vs-stochastics-volatility-comparison", "N165-relative-strength-index-rsi-overboughtoversold-levels", "R177-filtered-candle-patterns-oscillator-alternatives"]
seed_id: reversal_pattern_oscillator
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# RSI-Stochastics Dual Confirmation for Candle Reversal Filters

## Discovery Summary

R177 states any oscillator can filter candle patterns, but C149 reveals that RSI is less volatile than stochastics and reaches extremes less frequently, making its overbought/oversold readings rarer and more significant. N165 defines RSI extremes (70/30) and notes divergence warnings. The actionable connection: for a candle reversal pattern to be valid, require RSI to be in its extreme zone (>70 or <30) AND stochastics to be simultaneously in overbought/oversold territory, as C149 suggests best signals occur when both oscillators agree. This dual filter reduces false pattern signals because RSI extremes are infrequent, yet stochastics provides confirmation.

## Trading Implication

When a candle reversal pattern appears, only act if RSI is above 70 (or below 30) and stochastics is also in its corresponding extreme zone; avoid signals when only one oscillator is extreme.

## Supporting Notes

- [[C149-rsi-vs-stochastics-volatility-comparison]]
- [[N165-relative-strength-index-rsi-overboughtoversold-levels]]
- [[R177-filtered-candle-patterns-oscillator-alternatives]]

## Connection Type

**adds_condition** — Actionability score: 4/5
