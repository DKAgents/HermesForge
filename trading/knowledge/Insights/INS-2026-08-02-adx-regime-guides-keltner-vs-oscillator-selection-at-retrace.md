---
type: insight
date: 2026-08-02
actionability: 4
connection_type: adds_condition
domains: [concepts, edge-conditions, indicators]
sources: ["N190-keltner-channels", "E036-adx-based-indicator-selection", "C050-secondary-trend-retracement-range"]
seed_id: ma_crossover_adx_regime
tags: [insight, discovery, knowledge-evolution]
topic: knowledge
confidence: high
has_quotes: false
source: unknown
---
# ADX Regime Guides Keltner vs Oscillator Selection at Retracements

## Discovery Summary

E036-adx-based-indicator-selection establishes that ADX rising favors MA-based indicators while ADX falling favors oscillators. Keltner Channels (N190) are MA-based envelopes — meaning they are most reliable in trending regimes. C050 identifies secondary trend retracements (33%-67% of prior move) as key inflection zones where the market may resume the primary trend or deepen the correction. The non-obvious connection is that ADX direction at the moment price enters a Dow retracement zone (C050) determines whether Keltner Channel signals at those levels are trustworthy: rising ADX validates Keltner breakout signals within the retracement zone, while falling ADX suggests switching to oscillators to trade the range instead.

## Trading Implication

When price pulls back into the 33%-67% Fibonacci retracement zone, check ADX direction first: if ADX is rising, use Keltner Channel breakout signals to enter trend resumption trades; if ADX is falling, ignore Keltner signals and use oscillators to fade the range boundaries instead.

## Supporting Notes

- [[N190-keltner-channels]]
- [[E036-adx-based-indicator-selection]]
- [[C050-secondary-trend-retracement-range]]

## Connection Type

**adds_condition** — Actionability score: 4/5

## Related Notes
- [[INS-2026-08-23-use-breadth-oscillator-to-filter-secondary-trend-retracement|Use Breadth Oscillator to Filter Secondary Trend Retracements]]
- [[INS-2026-10-15-fibonacci-40-60-retracement-zone-for-pullback-entries|Fibonacci 40-60% retracement zone for pullback entries]]
- [[INS-2026-10-07-secondary-trend-retracement-zone-entry-filter|Secondary trend retracement zone entry filter]]
- [[INS-2026-09-08-adx-validates-when-keltner-channels-are-actionable|ADX validates when Keltner Channels are actionable]]
- [[C050-secondary-trend-retracement-range|Secondary Trend Retracement Range]]
- [[INS-2026-08-17-adx-regime-filters-keltner-channel-breakout-signals-at-retra|ADX Regime Filters Keltner Channel Breakout Signals at Retracements]]

## Related
- [[C152-macd-overbought-and-oversold-conditions]] — Use MACD overbought/oversold only when ADX is falling

- [[EN041-oscillator-entry-strategy-in-trending-markets]] — See EN041-oscillator-entry-strategy-in-trending-markets for the oscillator entry rules to apply when ADX is falling.

- [[N062-macd-divergence-analysis]] — See N062-macd-divergence-analysis for oscillator confirmation when ADX is falling at retracement zones

- [[N161-momentum-oscillator-construction]] — See N161-momentum-oscillator-construction for oscillator mechanics underlying the ADX-falling regime preference
