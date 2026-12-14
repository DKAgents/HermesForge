---
type: insight
date: 2026-12-13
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
# Dual Oscillator Confirmation for Reversal Candle Patterns

## Discovery Summary

R177 says any oscillator can filter candle reversal patterns, but the oscillator must already be in its presignal overbought/oversold area. C149 adds that RSI is less volatile than Stochastics and that the best confirmation occurs when both oscillators are simultaneously in overbought or oversold territory. N165 quantifies RSI extremes as above 70 or below 30 and notes that divergence from price warns of possible trend reversal. Together these notes turn R177's single-oscillator filter into a stricter dual-oscillator confirmation rule with RSI divergence as an additional reversal warning.

## Trading Implication

Before acting on a candle reversal pattern, require RSI to be above 70 or below 30 and Stochastics to be simultaneously in the same overbought/oversold territory; treat RSI divergence as added confirmation.

## Supporting Notes

- [[C149-rsi-vs-stochastics-volatility-comparison]]
- [[N165-relative-strength-index-rsi-overboughtoversold-levels]]
- [[R177-filtered-candle-patterns-oscillator-alternatives]]

## Connection Type

**adds_condition** — Actionability score: 4/5
