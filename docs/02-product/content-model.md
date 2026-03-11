# Content Model
Status: Active
Last updated: 2026-03-11

## Core content types

### Signal
Purpose:
- communicate what changed and why it is immediately relevant

Depth and tone:
- very short
- precise and neutral

Shelf life:
- short (hours to days)

### Expanded Context
Purpose:
- provide factual timeline and actor context around a signal

Depth and tone:
- short-to-medium
- disambiguating, non-opinionated

Shelf life:
- short (days to weeks)

### Analysis Piece
Purpose:
- explain implications and monitoring framework for investors

Depth and tone:
- medium-to-long
- thesis-driven and explicit about uncertainty

Shelf life:
- medium (weeks to months)

### Country Intelligence Entry
Purpose:
- capture durable country-specific investor intelligence

Depth and tone:
- deep and structured
- evidence-based, practical, and updateable

Shelf life:
- long (months to years, with updates)

### Market Data Entity (future)
Purpose:
- represent data series and dashboard objects used to interpret market behavior

Depth and tone:
- data-centric

Shelf life:
- continuous

## Relationship model
- signals link to expanded context and analysis
- analysis links to source signals and affected countries
- country pages link back to relevant signals and analysis
- market entities link to the event and country context that informs interpretation

## Terminology normalization
Use these terms consistently:
- `Signal`
- `Expanded Context`
- `Analysis`
- `Country Intelligence Entry`

Deprecated in central docs:
- `News Post`
- `Country Insight` as a top-level model label
