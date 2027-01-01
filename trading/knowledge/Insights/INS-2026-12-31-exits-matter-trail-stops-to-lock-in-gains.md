---
type: insight
date: 2026-12-31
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
# Exits Matter: Trail Stops to Lock In Gains

## Discovery Summary

C245-stop-order establishes that stop orders are the mechanism for both entries and protective exits. EN071-pivot-point-buy-signal-rules pairs every buy-stop entry with a protective sell stop, but that stop is static. RG023-pf-trailing-stop-adjustment adds the crucial follow-through: as repeat buy signals occur in an uptrend, raise the stop to just below the latest o column. This operationalizes Murphy's insight — the entry only starts the trade; the evolving stop placement determines whether profits are protected.

## Trading Implication

When using pivot or P&F bullish signals, place an initial protective sell stop per the setup, then trail it upward at each new buy signal/structure rather than leaving the original stop in place.

## Supporting Notes

- [[RG023-pf-trailing-stop-adjustment]]
- [[C245-stop-order]]
- [[EN071-pivot-point-buy-signal-rules]]

## Connection Type

**reveals_sequence** — Actionability score: 4/5
