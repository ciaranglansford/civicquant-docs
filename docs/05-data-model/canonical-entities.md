# Canonical Entities
Status: Active
Last updated: 2026-03-11

## Purpose
Define shared platform entities used across ingestion, analysis, country intelligence, and frontend delivery.

## Core entities
- `RawMessage`: immutable source observation
- `Extraction`: structured reported-claim representation of a message
- `RoutingDecision`: deterministic triage/action metadata
- `Event`: canonical cluster of related observations
- `EntityMention`: normalized links (country, org, person, ticker)
- `Signal`: user-facing fast update derived from event context
- `Analysis`: investor interpretation linked to signals/events
- `CountryIntelligenceEntry`: durable country reference content
- `MarketEntity` (future): market datasets and indicators connected to events/themes

## Relationship baseline
- raw messages generate extractions
- extractions and routing decisions update events
- events drive feed events and signal generation
- signals and events feed analysis workflows
- analysis and signals attach to country intelligence entries
- market entities link to events, analysis, and countries (future)

## Entity ownership notes
- event canonicalization logic is backend-owned
- frontend consumes entity outputs, it does not define canonical entity rules
- central docs define semantic meaning and boundaries
