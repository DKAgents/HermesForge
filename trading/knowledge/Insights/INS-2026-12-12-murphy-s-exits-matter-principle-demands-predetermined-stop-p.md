---
type: insight
date: 2026-12-12
actionability: 4
connection_type: confirms_risk_rule
domains: [concepts, risk-guidelines, rules]
sources: ["RG023-pf-trailing-stop-adjustment", "C245-stop-order", "EN071-pivot-point-buy-signal-rules"]
seed_id: system_exit_design
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: Murphy - Technical Analysis of the Financial Markets
---
# Murphy's Exits-Matter Principle Demands Predetermined Stop Placement

## Discovery Summary

Murphy's quote in C245-stop-order — 'Stop prices are strongly recommended to limit losses and protect profits' — captures the exit-first principle. EN071-pivot-point-buy-signal-rules applies it by requiring a protective sell stop below the current day's low immediately after a buy stop is elected, while RG023-pf-trailing-stop-adjustment makes exits dynamic by trailing the stop below the latest o column in an uptrend. These stop-placement rules are the concrete mechanism for making exits matter more than entries.

## Trading Implication

Before or immediately upon entering a long signal, set a protective sell stop at the relevant structural level — below the current day's low or the latest P&F o column — and trail it as the trend produces new signals.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5

## Related Notes
- [[INS-2026-10-27-exits-matter-more-stop-placement-rules-edge|Exits matter more: stop placement rules edge]]
