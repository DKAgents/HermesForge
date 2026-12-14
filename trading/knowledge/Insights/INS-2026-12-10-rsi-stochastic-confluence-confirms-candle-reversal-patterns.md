---
type: insight
date: 2026-12-10
actionability: 4
connection_type: creates_filter
domains: [candle_patterns, indicators, oscillator_filtering, trading_rules]
sources: ["C149-rsi-vs-stochastics-volatility-comparison", "N165-relative-strength-index-rsi-overboughtoversold-levels", "R177-filtered-candle-patterns-oscillator-alternatives"]
seed_id: reversal_pattern_oscillator
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# RSI-Stochastic Confluence Confirms Candle Reversal Patterns

## Discovery Summary

C149 RSI vs. Stochastics Volatility Comparison states that the best oscillator signals occur when RSI and stochastics are simultaneously overbought or oversold, with RSI being less volatile and reaching extremes less frequently. R177 Filtered Candle Patterns — Oscillator Alternatives requires that any oscillator be in its presignal overbought/oversold area before a candle reversal pattern is valid. N165 provides RSI's standard overbought/oversold thresholds of 70 and 30. Therefore, reversal candle patterns should be filtered by requiring both RSI and stochastics to be in overbought/oversold territory simultaneously, using RSI's 70/30 extremes as the confirmation threshold.

## Trading Implication

When a candle reversal pattern appears, enter only if RSI and stochastics are both overbought (for bearish reversals) or both oversold (for bullish reversals). This reduces false reversal signals and aligns with Murphy's noted best-signal confluence.

## Supporting Notes

- [[C149-rsi-vs-stochastics-volatility-comparison]]
- [[N165-relative-strength-index-rsi-overboughtoversold-levels]]
- [[R177-filtered-candle-patterns-oscillator-alternatives]]

## Connection Type

**creates_filter** — Actionability score: 4/5

## Related Notes
- [[C149-rsi-vs-stochastics-volatility-comparison|RSI vs. Stochastics Volatility Comparison]]
