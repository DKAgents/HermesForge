---
type: insight
date: 2026-12-19
actionability: 3
connection_type: creates_filter
domains: [concepts, indicators, market_regime, trading_rules]
sources: ["C128-moving-averages-as-oscillators-via-double-crossover", "R323-triple-crossover-method-moving-averages", "N037-triple-crossover-method-4-9-18-day-moving-average"]
seed_id: pattern_regime
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Triple Crossover Whipsaws Filtered by MA Oscillator Regime

## Discovery Summary

C128 explains that the difference between two moving averages can be viewed as an oscillator, as in MACD, which encodes whether moving averages are spread apart or entangled. R323 and N037 present triple crossover methods as trend-following signals, but these are vulnerable to whipsaws in ranging or volatile markets. The double-crossover oscillator concept can therefore act as a regime filter: only act on triple-crossover signals when the MA oscillator is meaningfully displaced from zero and expanding, not oscillating randomly around it.

## Trading Implication

Before taking a 4-9-18 or equivalent triple-crossover signal, check the short/long MA spread or MACD histogram. If it is near zero and flipping sign, treat the regime as ranging and stand aside; wait for oscillator expansion before honoring the crossover signal.

## Supporting Notes

- [[C128-moving-averages-as-oscillators-via-double-crossover]]
- [[R323-triple-crossover-method-moving-averages]]
- [[N037-triple-crossover-method-4-9-18-day-moving-average]]

## Connection Type

**creates_filter** — Actionability score: 3/5
