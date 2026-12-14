---
type: insight
date: 2026-12-10
actionability: 4
connection_type: confirms_risk_rule
domains: [pivot-point trading rules, risk-guidelines, stop-order concept]
sources: ["RG023-pf-trailing-stop-adjustment", "C245-stop-order", "EN071-pivot-point-buy-signal-rules"]
seed_id: system_exit_design
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: Murphy - Technical Analysis of the Financial Markets
---
# Murphy's exit insight validates stop placement and trailing

## Discovery Summary

EN071-pivot-point-buy-signal-rules defines entries but immediately pairs each with protective sell stops below the current day's low or open, reinforcing C245-stop-order's point that sell stops limit losses and protect profits. RG023-pf-trailing-stop-adjustment then shows how to trail those stops as P&F signals repeat. This sequence embodies Murphy's insight that exits matter more than entries: the buy stop only starts the trade, while stop placement and trailing determine the outcome.

## Trading Implication

Traders should treat protective stop placement as the primary decision when entering a pivot-point buy, placing it under the current day's low or open, then trailing it using P&F column extremes as the trend advances.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5

## Related Notes
- [[RG020-protective-sell-stops-on-point-and-figure-charts|Protective Sell Stops on Point and Figure Charts]]
- [[INS-2026-10-27-exits-matter-more-stop-placement-rules-edge|Exits matter more: stop placement rules edge]]
