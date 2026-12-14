---
type: insight
date: 2026-12-09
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
# Structural Stop Placement Aligns with Exits-First Principle

## Discovery Summary

The three notes collectively reinforce that protective stops should be anchored to price structure, not arbitrary levels. RG023-pf-trailing-stop-adjustment trails stops just below the latest o column in uptrends, EN071-pivot-point-buy-signal-rules places a sell stop below the current day's low after a buy stop is elected, and C245-stop-order describes stop orders as essential for limiting losses and protecting profits. This consistency supports Murphy's insight that exits (stop placement) matter more than entries, as all three rules prioritize predefined structural exit points over entry timing.

## Trading Implication

Traders should replace arbitrary percentage-based stops with structural stops (e.g., below recent swing lows, P&F column lows, or day's low) and trail them systematically as the trend advances, ensuring exits are always aligned with price action rather than intuition.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5

## Related Notes
- [[C245-stop-order|Stop Order]]
