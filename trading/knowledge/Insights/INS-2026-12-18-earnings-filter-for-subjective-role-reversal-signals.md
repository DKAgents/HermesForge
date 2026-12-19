---
type: insight
date: 2026-12-18
actionability: 5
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
# Earnings Filter for Subjective Role-Reversal Signals

## Discovery Summary

E005-subjectivity-in-defining-significant-penetration exposes a weakness in role-reversal rules like C065-previous-support-as-future-resistance-in-downtrend and R029-speed-resistance-lines-role-reversal: determining 'significant' penetration is subjective. Adding a mandatory pre-trade earnings calendar check (as per the seed) acts as a binary filter, eliminating false role-reversal signals that often occur around earnings volatility. This turns a vague concept into a rule-based decision, improving reliability.

## Trading Implication

Before acting on any role-reversal setup (support/resistance or speedline), verify the company's earnings date; if within 7 days, skip the trade to avoid false breakouts.

## Supporting Notes

- [[E005-subjectivity-in-defining-significant-penetration]]
- [[C065-previous-support-as-future-resistance-in-downtrend]]
- [[R029-speed-resistance-lines-role-reversal]]

## Connection Type

**creates_filter** — Actionability score: 5/5
