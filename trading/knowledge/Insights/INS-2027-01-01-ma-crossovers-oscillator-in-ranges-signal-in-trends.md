---
type: insight
date: 2027-01-01
actionability: 3
connection_type: creates_filter
domains: [concepts, indicators, market_regime, rules]
sources: ["C128-moving-averages-as-oscillators-via-double-crossover", "R323-triple-crossover-method-moving-averages", "N037-triple-crossover-method-4-9-18-day-moving-average"]
seed_id: pattern_regime
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# MA Crossovers: Oscillator in Ranges, Signal in Trends

## Discovery Summary

C128 shows that comparing two moving averages creates an oscillator, so the double crossover concept can be read as range-bound oscillator behavior. R323 and N037 define the triple crossover (notably 4/9/18) as a trend-following signal generator. In volatile or ranging markets, those crossover signals are prone to whipsaw; the oscillator interpretation from C128 supplies the edge condition: treat the MA spread as an oscillator in non-trending regimes, and reserve crossover confirmations for trending regimes.

## Trading Implication

Filter 4/9/18 or other MA crossover signals with a regime check; in ranging/volatile conditions, fade the MA-difference oscillator at extremes instead of taking every crossover as a trend signal.

## Supporting Notes

- [[C128-moving-averages-as-oscillators-via-double-crossover]]
- [[R323-triple-crossover-method-moving-averages]]
- [[N037-triple-crossover-method-4-9-18-day-moving-average]]

## Connection Type

**creates_filter** — Actionability score: 3/5
