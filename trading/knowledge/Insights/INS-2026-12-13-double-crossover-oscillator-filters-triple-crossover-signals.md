---
type: insight
date: 2026-12-13
actionability: 3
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
# Double-crossover oscillator filters triple-crossover signals in ranges

## Discovery Summary

C128 explains that the difference between two moving averages can be viewed as an oscillator, as in MACD, while R323 and N037 define the 4-9-18 triple crossover as a trend-following entry rule. The non-obvious link is that the 4-18 moving-average spread can be read as that oscillator, creating a regime filter: when the spread is flat or contracting, the market is likely ranging and triple-crossover signals will whipsaw. In volatile or ranging conditions, traders should set aside 4-9-18 crossovers until the 4-18 spread expands on the side of the intended trade.

## Trading Implication

Before acting on a 4/9/18 triple crossover, check whether the 4-18 spread is on the same side of zero and widening; if it is flat or contracting, stand aside. This suppresses trend-following entries during the volatile, ranging regimes where crossover signals fail most often.

## Supporting Notes

- [[C128-moving-averages-as-oscillators-via-double-crossover]]
- [[R323-triple-crossover-method-moving-averages]]
- [[N037-triple-crossover-method-4-9-18-day-moving-average]]

## Connection Type

**creates_filter** — Actionability score: 3/5

## Related Notes
- [[INS-2026-09-14-double-crossover-as-oscillator-filter|Double crossover as oscillator filter]]
