---
type: insight
date: 2026-12-15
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
# Trail Pivot Stops with P&F Method

## Discovery Summary

EN071 pivot point buy signals define an entry and an initial protective stop below the current day's low, but they do not specify how to adjust the stop as the trade moves in your favor. RG023 provides a concrete trailing technique from point-and-figure analysis: raise the stop to just below the latest o column in an uptrend. Combined with Murphy's emphasis (C245) that exits matter more than entries, this reveals a sequence: first enter per EN071, then immediately apply the P&F trailing rule to lock in profits and stay with the trend.

## Trading Implication

After a pivot point buy stop is triggered, set the initial stop below today's low, then trail it upward to just below each new o column on the P&F chart, protecting gains without prematurely exiting.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**reveals_sequence** — Actionability score: 4/5

## Related Notes
- [[EN071-pivot-point-buy-signal-rules|Pivot Point Buy Signal Rules]]
- [[INS-2026-10-10-exits-matter-trail-stops-after-pivot-point-buy-signals|Exits matter: trail stops after pivot-point buy signals]]
- [[INS-2026-10-27-exits-matter-more-stop-placement-rules-edge|Exits matter more: stop placement rules edge]]
