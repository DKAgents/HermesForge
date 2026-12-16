---
type: insight
date: 2026-12-15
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
# Oscillator Filter for Triple Crossover Whipsaws

## Discovery Summary

R323 and N037 present the triple crossover rule (4/9/18) but provide no regime condition, leaving it exposed to whipsaws. C128 shows that a double crossover can be viewed as an oscillator, as in MACD. In a choppy/ranging market, the spread between moving averages oscillates around zero, so the triple crossover's signals become unreliable. Converting one of the crossover pairs into an oscillator gives a concrete filter for whether the market is trending enough to act on the 4/9/18 signals.

## Trading Implication

Before taking a 4/9/18 triple crossover signal, check the corresponding moving-average differential (e.g., 9 vs 18) for zero-line position and expansion; ignore crossover signals when that oscillator is flat or crossing back and forth around zero.

## Supporting Notes

- [[C128-moving-averages-as-oscillators-via-double-crossover]]
- [[R323-triple-crossover-method-moving-averages]]
- [[N037-triple-crossover-method-4-9-18-day-moving-average]]

## Connection Type

**creates_filter** — Actionability score: 3/5
