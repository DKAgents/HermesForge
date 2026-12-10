---
type: insight
date: 2026-12-09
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
# Dual Oscillator Confirmation with RSI Filter for Reversal Patterns

## Discovery Summary

C149-rsi-vs-stochastics-volatility-comparison notes that RSI is less volatile and reaches extremes less frequently than Stochastics, so simultaneous overbought/oversold readings from both provide stronger confirmation. R177-filtered-candle-patterns-oscillator-alternatives states any oscillator can filter candle patterns if it is in its presignal area, while N165-relative-strength-index-rsi-overboughtoversold-levels defines RSI extremes (70/30) and warns of reversals on divergence. Together, this implies using RSI's less frequent extremes as a more selective filter for candle patterns, and requiring Stochastics to also be at an extreme for confirmation.

## Trading Implication

Only trade candle reversal patterns when RSI is in its presignal zone (above 70 or below 30) AND Stochastics is simultaneously overbought or oversold, as this dual condition filters out weaker signals and increases reliability.

## Supporting Notes

- [[C149-rsi-vs-stochastics-volatility-comparison]]
- [[N165-relative-strength-index-rsi-overboughtoversold-levels]]
- [[R177-filtered-candle-patterns-oscillator-alternatives]]

## Connection Type

**adds_condition** — Actionability score: 4/5
