---
type: insight
date: 2026-12-15
actionability: 4
connection_type: creates_filter
domains: [concepts, edge-conditions, risk-guidelines, rules]
sources: ["E005-subjectivity-in-defining-significant-penetration", "C065-previous-support-as-future-resistance-in-downtrend", "R029-speed-resistance-lines-role-reversal"]
seed_id: lesson-a-c8b706
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Earnings Filter for Role-Reversal Entries

## Discovery Summary

The notes E005, C065, and R029 all emphasize that support/resistance role-reversal is a core concept but suffers from subjective interpretation of 'significant penetration' (E005, Murphy p.83). This subjectivity can lead to false signals, as seen when previous support becomes resistance (C065) or speedlines reverse roles (R029). The seed question addresses this weakness by adding a mandatory binary filter: checking for earnings within 7 days before taking a role-reversal trade. This filter is non-obvious because it combines fundamental event risk with technical role-reversal, reducing the chance of entering a trade that gets whipsawed by earnings-driven volatility.

## Trading Implication

Before entering any trade based on support/resistance role-reversal, a trader must verify that the underlying asset has no scheduled earnings announcement within the next 7 calendar days. If earnings are within that window, the trade is skipped, as the technical signal is less reliable due to potential fundamental shocks.

## Supporting Notes

- [[E005-subjectivity-in-defining-significant-penetration]]
- [[C065-previous-support-as-future-resistance-in-downtrend]]
- [[R029-speed-resistance-lines-role-reversal]]

## Connection Type

**creates_filter** — Actionability score: 4/5
