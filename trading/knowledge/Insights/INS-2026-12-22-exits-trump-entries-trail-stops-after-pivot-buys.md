---
type: insight
date: 2026-12-22
actionability: 4
connection_type: reveals_sequence
domains: [order-types, pivot-points, point-and-figure, risk-guidelines, trading-rules]
sources: ["RG023-pf-trailing-stop-adjustment", "C245-stop-order", "EN071-pivot-point-buy-signal-rules"]
seed_id: system_exit_design
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Exits trump entries: trail stops after pivot buys

## Discovery Summary

Murphy's quote in C245 that stop prices are strongly recommended to limit losses and protect profits directly supports RG023's trailing stop guideline, which locks in gains as trends continue. EN071 defines a precise entry trigger (buy stop above prior high) and an initial protective sell stop below the current day's low, but the real edge comes from the subsequent exit management. RG023 adds the missing sequence: after the EN071 entry is filled, trail the protective stop upward just below the latest P&F o column, so exits are systematically adjusted as the trend matures. Thus, the entry rule is only the beginning; the stop placement and trailing rules determine actual profitability.

## Trading Implication

Traders using EN071 pivot point buy signals should first place the protective sell stop below the current day's low, then trail it upward using RG023's P&F o-column rule as the uptrend persists. This makes exit management mechanical and prioritizes profit protection over entry timing.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**reveals_sequence** — Actionability score: 4/5

## Related Notes
- [[INS-2026-10-10-exits-matter-trail-stops-after-pivot-point-buy-signals|Exits matter: trail stops after pivot-point buy signals]]
- [[EN071-pivot-point-buy-signal-rules|Pivot Point Buy Signal Rules]]
