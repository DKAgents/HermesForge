---
type: insight
date: 2026-12-04
actionability: 4
connection_type: reveals_sequence
domains: [concepts, risk-guidelines, rules]
sources: ["RG023-pf-trailing-stop-adjustment", "C245-stop-order", "EN071-pivot-point-buy-signal-rules"]
seed_id: system_exit_design
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Exit-first stop placement sequence improves trade outcomes

## Discovery Summary

Murphy's quote in C245-stop-order frames stops as the primary way to limit losses and protect profits. EN071-pivot-point-buy-signal-rules operationalizes this by requiring a protective sell stop below the current day's low immediately after a buy stop is elected. RG023-pf-trailing-stop-adjustment then extends the exit plan: as repeat signals appear, the stop is trailed below the latest o column in an uptrend. Together they show that entries are merely triggers, while the sequence of stop placements determines whether profits are actually protected.

## Trading Implication

Before entering on a pivot-point buy signal, place the protective sell stop below the current day's low; as the trend continues and new signals occur, trail the stop below the latest P&F o column. Treat exit/stop management as the primary driver of trade performance rather than focusing on the entry signal alone.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**reveals_sequence** — Actionability score: 4/5

## Related Notes
- [[EN071-pivot-point-buy-signal-rules|Pivot Point Buy Signal Rules]]
