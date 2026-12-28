---
type: insight
date: 2026-12-27
actionability: 4
connection_type: confirms_risk_rule
domains: [concepts, indicators, trading rules]
sources: ["C366-secondary-trends", "EN041-oscillator-entry-strategy-in-trending-markets", "N186-mcclellan-oscillator"]
seed_id: oscillator_trending_market
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Oscillator Extremes Confirm Avoiding Counter-Trend Trades

## Discovery Summary

EN041 (Oscillator Entry Strategy in Trending Markets) explicitly says to buy oversold conditions in an uptrend and sell overbought conditions in a downtrend—not to fade extremes against the primary trend. N186 (McClellan Oscillator) provides a breadth-based overbought/oversold signal, but in strong trends such oscillators can remain stretched, making counter-trend entries dangerous. C366 (Secondary Trends) frames these stretched conditions as corrections/rallies within the primary trend, which is exactly when trend-aligned oscillator entries should be used.

## Trading Implication

In a primary uptrend, ignore overbought McClellan readings as shorting signals and instead treat deep oversold breadth as a buy during secondary corrections; reverse the logic in a primary downtrend.

## Supporting Notes

- [[C366-secondary-trends]]
- [[EN041-oscillator-entry-strategy-in-trending-markets]]
- [[N186-mcclellan-oscillator]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5

## Related Notes
- [[EN041-oscillator-entry-strategy-in-trending-markets|Oscillator Entry Strategy in Trending Markets]]
