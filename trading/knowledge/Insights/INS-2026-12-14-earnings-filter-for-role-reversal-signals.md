---
type: insight
date: 2026-12-14
actionability: 4
connection_type: adds_condition
domains: [concepts, indicators, patterns, risk guidelines, trading rules]
sources: ["E005-subjectivity-in-defining-significant-penetration", "C065-previous-support-as-future-resistance-in-downtrend", "R029-speed-resistance-lines-role-reversal"]
seed_id: lesson-a-c8b706
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Earnings Filter for Role-Reversal Signals

## Discovery Summary

E005-subjectivity-in-defining-significant-penetration exposes a core weakness in role-reversal rules like C065-previous-support-as-future-resistance-in-downtrend and R029-speed-resistance-lines-role-reversal: determining whether a penetration is significant is subjective. An earnings calendar filter directly addresses this by mandating that no role-reversal entry be taken if earnings occur within 7 days, since earnings-driven price moves can create misleading breaks or bounces that are not structurally significant. This turns a subjective technical judgment into a binary pre-trade filter, improving signal quality without overcomplicating the technical setup.

## Trading Implication

Before acting on any support-becomes-resistance or speedline role-reversal signal, check the company's earnings date; if earnings are within 7 days, skip the trade and wait for post-earnings confirmation of the penetration.

## Supporting Notes

- [[E005-subjectivity-in-defining-significant-penetration]]
- [[C065-previous-support-as-future-resistance-in-downtrend]]
- [[R029-speed-resistance-lines-role-reversal]]

## Connection Type

**adds_condition** — Actionability score: 4/5
