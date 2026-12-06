---
type: insight
date: 2026-12-01
actionability: 4
connection_type: reveals_sequence
domains: [concepts, risk-guidelines, trading-rules]
sources: ["RG023-pf-trailing-stop-adjustment", "C245-stop-order", "EN071-pivot-point-buy-signal-rules"]
seed_id: system_exit_design
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Exits Matter: Systematic Stops from Entry to Trail

## Discovery Summary

EN071 pivot point buy rules place a protective sell stop below the current day's low (or open) at the same time the entry buy stop is set, while C245 stop-order mechanics explain how sell stops limit losses and can be trailed. RG023 then provides a trailing-stop method: in an uptrend, raise the stop to just below the latest P&F o-column as new buy signals appear. This sequence operationalizes Murphy's idea that exits matter more than entries by making stop placement as systematic as entry triggers.

## Trading Implication

A trader should define the protective stop before placing each entry order—using the signal-specific levels in EN071—and then trail it using the P&F column rule in RG023 after each confirmation, rather than managing exits ad hoc.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**reveals_sequence** — Actionability score: 4/5

## Related Notes
- [[INS-2026-10-27-exits-matter-more-stop-placement-rules-edge|Exits matter more: stop placement rules edge]]
