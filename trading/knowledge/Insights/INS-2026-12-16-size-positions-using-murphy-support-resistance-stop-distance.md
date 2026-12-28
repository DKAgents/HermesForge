---
type: insight
date: 2026-12-16
actionability: 4
connection_type: confirms_risk_rule
domains: [concepts, risk_guidelines, trading_rules]
sources: ["C065-previous-support-as-future-resistance-in-downtrend", "EN069-price-gaps-as-support-and-resistance-for-timing"]
seed_id: support_stop_sizing
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: Murphy - Technical Analysis of the Financial Markets
---
# Size positions using Murphy support/resistance stop distance

## Discovery Summary

C065 (Murphy p.83) identifies prior support as resistance in a downtrend, while EN069 says to sell rallies into gap lower edges with stops above the gap. Both Murphy rules give precise entry and stop levels. The distance from entry to stop is the per-share risk, so position size can be set by dividing fixed account risk by that stop distance. This confirms and operationalizes the risk rule that support/resistance determines stop distance, which determines position size.

## Trading Implication

In a downtrend, short bounces into prior-support-turned-resistance and/or gap lower edges, with stops just above those levels. Size each position as risk per trade divided by the stop distance to keep risk consistent.

## Supporting Notes

- [[C065-previous-support-as-future-resistance-in-downtrend]]
- [[EN069-price-gaps-as-support-and-resistance-for-timing]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5

## Related Notes
- [[INS-2026-12-21-short-bounces-into-prior-support-using-gap-entry-and-stop|Short Bounces into Prior Support Using Gap Entry and Stop]]
