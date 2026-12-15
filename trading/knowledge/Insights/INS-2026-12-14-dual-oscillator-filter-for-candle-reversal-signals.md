---
type: insight
date: 2026-12-14
actionability: 4
connection_type: creates_filter
domains: [concepts, indicators, patterns, trading_rules]
sources: ["C149-rsi-vs-stochastics-volatility-comparison", "N165-relative-strength-index-rsi-overboughtoversold-levels", "R177-filtered-candle-patterns-oscillator-alternatives"]
seed_id: reversal_pattern_oscillator
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Dual oscillator filter for candle reversal signals

## Discovery Summary

R177 states that any oscillator can filter candle patterns, but only when the oscillator is in its presignal overbought/oversold area. C149 adds that RSI and Stochastics give their best confirmation when both are simultaneously overbought or oversold. N165 defines RSI's overbought/oversold zones as 70/30, typically using 9 or 14 periods. Together, these notes imply a stricter reversal-pattern filter: require both RSI and Stochastics to be in their extreme zones before acting on a candle reversal signal.

## Trading Implication

Traders should wait for RSI and Stochastics to be simultaneously overbought for long reversals or simultaneously oversold for short reversals before taking a candle reversal pattern. This reduces false signals by ignoring patterns confirmed by only one oscillator.

## Supporting Notes

- [[C149-rsi-vs-stochastics-volatility-comparison]]
- [[N165-relative-strength-index-rsi-overboughtoversold-levels]]
- [[R177-filtered-candle-patterns-oscillator-alternatives]]

## Connection Type

**creates_filter** — Actionability score: 4/5
