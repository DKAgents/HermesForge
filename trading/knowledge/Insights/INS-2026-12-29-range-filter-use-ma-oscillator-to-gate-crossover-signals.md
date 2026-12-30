---
type: insight
date: 2026-12-29
actionability: 3
connection_type: creates_filter
domains: [concepts, indicators, rules]
sources: ["C128-moving-averages-as-oscillators-via-double-crossover", "R323-triple-crossover-method-moving-averages", "N037-triple-crossover-method-4-9-18-day-moving-average"]
seed_id: pattern_regime
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Range Filter: Use MA Oscillator to Gate Crossover Signals

## Discovery Summary

C128 shows that subtracting two moving averages turns a double crossover into an oscillator (MACD), whose value measures convergence/divergence of trend. R323 and N037 describe triple crossover signals (e.g., 4/9/18) that buy/sell on average crossings. In ranging or volatile markets these crossings whipsaw, but the MA-difference oscillator can identify that regime because the averages stay tangled near zero; trending conditions show the oscillator expanding. Thus the same MA machinery provides a regime filter for the crossover rules.

## Trading Implication

Before taking a 4/9/18 triple crossover signal, confirm the double-MA oscillator is not flat or near zero; when the oscillator is coiling or reversing, favor standing aside because the crossover has lower reliability.

## Supporting Notes

- [[C128-moving-averages-as-oscillators-via-double-crossover]]
- [[R323-triple-crossover-method-moving-averages]]
- [[N037-triple-crossover-method-4-9-18-day-moving-average]]

## Connection Type

**creates_filter** — Actionability score: 3/5
