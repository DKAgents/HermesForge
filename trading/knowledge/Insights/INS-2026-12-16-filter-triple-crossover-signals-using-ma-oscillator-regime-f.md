---
type: insight
date: 2026-12-16
actionability: 4
connection_type: creates_filter
domains: [concepts, indicators, trading_rules]
sources: ["C128-moving-averages-as-oscillators-via-double-crossover", "R323-triple-crossover-method-moving-averages", "N037-triple-crossover-method-4-9-18-day-moving-average"]
seed_id: pattern_regime
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Filter triple crossover signals using MA oscillator regime filter

## Discovery Summary

C128 shows that a moving-average double crossover can be viewed as an oscillator (MACD style), while R323/N037 propose taking 4/9/18 triple crossover signals. These crossover signals are prone to whipsaws in ranging or volatile markets, but the oscillator view supplies a regime edge condition: the MA spread itself indicates whether a trend is present. A trader can therefore filter triple crossover entries by requiring the MA-difference oscillator to be on the same side of zero and expanding, not near zero.

## Trading Implication

When using the 4/9/18 triple crossover, compute an MA-difference oscillator (e.g., 9-18 or 4-18) and only take long signals when it is above zero and expanding, and short signals when it is below zero and expanding; ignore signals when it is flat or crossing zero.

## Supporting Notes

- [[C128-moving-averages-as-oscillators-via-double-crossover]]
- [[R323-triple-crossover-method-moving-averages]]
- [[N037-triple-crossover-method-4-9-18-day-moving-average]]

## Connection Type

**creates_filter** — Actionability score: 4/5
