---
type: insight
date: 2026-11-29
actionability: 3
connection_type: creates_filter
domains: [concepts, indicators, rules]
sources: ["C366-secondary-trends", "EN041-oscillator-entry-strategy-in-trending-markets", "N186-mcclellan-oscillator"]
seed_id: oscillator_trending_market
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Secondary Trend Filter for Oscillator Entries

## Discovery Summary

The EN041 rule from 'Oscillator Entry Strategy in Trending Markets' advises buying oversold conditions in an uptrend, but in strong primary trends, oscillators like the N186 McClellan Oscillator can remain at extremes for extended periods, producing premature signals. The concept of C366 Secondary Trends (intermediate counter-trend moves lasting weeks to months) suggests that such oversold readings may occur within a strong secondary decline, which is exactly when counter-trend entries are most risky. Therefore, the secondary trend acts as a filter: only act on oscillator extremes when the secondary trend is not strongly against the primary trend, or when a reversal in the secondary trend is confirmed.

## Trading Implication

Before buying oversold in an uptrend or selling overbought in a downtrend, check the direction and strength of the secondary trend. If the secondary trend is aggressively counter to the primary trend, wait for secondary trend exhaustion or a confirmed turn before entering.

## Supporting Notes

- [[C366-secondary-trends]]
- [[EN041-oscillator-entry-strategy-in-trending-markets]]
- [[N186-mcclellan-oscillator]]

## Connection Type

**creates_filter** — Actionability score: 3/5

## Related Notes
- [[EN041-oscillator-entry-strategy-in-trending-markets|Oscillator Entry Strategy in Trending Markets]]
