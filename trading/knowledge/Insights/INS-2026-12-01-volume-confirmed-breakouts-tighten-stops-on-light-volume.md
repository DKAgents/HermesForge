---
type: insight
date: 2026-12-01
actionability: 4
connection_type: confirms_risk_rule
domains: [indicators, patterns, rules]
sources: ["N043-flag-and-pennant-summary-characteristics", "R082-breakouts-must-be-accompanied-by-heavy-volume", "N013-volume-as-a-filter-for-false-breakouts"]
seed_id: vol_diverge_stop
tags: [insight, discovery, knowledge-evolution]
topic: general
confidence: high
has_quotes: false
source: unknown
---
# Volume-Confirmed Breakouts: Tighten Stops on Light Volume

## Discovery Summary

N013 warns that a light-volume breakout is likely false, especially if followed by a heavy-volume decline. R082 confirms that all valid breakouts require heavy volume. N043 shows that flag and pennant patterns have this exact volume signature: heavy volume on the flagpole, light volume during consolidation, and heavy volume on breakout. Together, these notes establish that volume confirms breakout validity, and its absence should trigger defensive action.

## Trading Implication

Treat any breakout without a volume surge as suspect; tighten stops to just below the breakout level or the pattern boundary, and exit if a subsequent move on heavy volume goes against the position.

## Supporting Notes

- [[N043-flag-and-pennant-summary-characteristics]]
- [[R082-breakouts-must-be-accompanied-by-heavy-volume]]
- [[N013-volume-as-a-filter-for-false-breakouts]]

## Connection Type

**confirms_risk_rule** — Actionability score: 4/5
