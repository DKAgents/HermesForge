---
type: insight
date: 2026-12-17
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
# Pivot entries, P&F trailing stops: exits drive profitability

## Discovery Summary

EN071 pivot-point buy rules detail the entry trigger (buy stop above prior high) but immediately define a protective sell stop below the day's low. C245 confirms a sell stop is the right tool to cap losses or protect profits, and Murphy's cited dictum emphasizes exits over entries. RG023 completes the sequence: once the pivot entry is active, trail the protective stop upward to just below the latest o column in an uptrend, letting the exit rule—not the entry signal—determine captured gains.

## Trading Implication

After a pivot buy stop is elected, place the protective sell stop under the current day's low; then trail it upward using P&F columns as the trend advances, prioritizing stop management over entry refinement.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**reveals_sequence** — Actionability score: 4/5
