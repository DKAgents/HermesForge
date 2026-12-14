---
type: insight
date: 2026-12-11
actionability: 4
connection_type: confirms_risk_rule
domains: [concepts, risk-guidelines, rules]
sources: ["RG023-pf-trailing-stop-adjustment", "C245-stop-order", "EN071-pivot-point-buy-signal-rules"]
seed_id: system_exit_design
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Exits Matter: P&F Trailing Stops and Pivot Point Rules

## Discovery Summary

Murphy's insight that exits matter more than entries is operationalized by specific stop placement rules. RG023's P&F trailing stop adjusts to just below the latest o column or above the latest x column, while EN071's pivot point rules place protective sell stops below the day's low or today's open. Both prioritize deterministic stop levels that lock in profits or limit losses, directly supporting Murphy's emphasis on exit strategy over entry timing.

## Trading Implication

Traders should always define and trail protective stops using structural reference points (e.g., P&F columns or pivot day extremes) rather than arbitrary percentages, ensuring exits are systematically managed to protect capital.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5

## Related Notes
- [[RG020-protective-sell-stops-on-point-and-figure-charts|Protective Sell Stops on Point and Figure Charts]]
- [[INS-2026-10-27-exits-matter-more-stop-placement-rules-edge|Exits matter more: stop placement rules edge]]
- [[INS-2026-09-16-volume-confirmed-breakout-stop-placement-rule|Volume-Confirmed Breakout Stop Placement Rule]]
