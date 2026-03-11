# Terminology
Status: Active
Last updated: 2026-03-11

## Canonical terms
- `Signal`: short, high-signal event update
- `Expanded Context`: factual context layer attached to a signal
- `Analysis`: investor-focused interpretation of implications
- `Country Intelligence`: durable country-level investor knowledge base
- `Event`: canonical cluster of related observations
- `Feed Event`: API-facing event representation for frontend consumption
- `Reported Claim`: extracted claim from source bulletin, not confirmed truth

## Semantics that must not drift
- `confidence`: extraction/classification confidence, not factual certainty
- `impact_score`: significance signal, not truth score
- raw observations remain immutable source-of-record data

## Deprecated or non-canonical terms in central docs
- `News Post` -> use `Expanded Context`
- `Country Insight` (as top-level type) -> use `Country Intelligence Entry`

## Cross-repo normalization notes
Frontend and backend docs must use canonical terms above when describing shared contracts or entities.
