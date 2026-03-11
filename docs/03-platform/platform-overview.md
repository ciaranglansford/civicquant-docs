# Platform Overview
Status: Active
Last updated: 2026-03-11

## System definition
CivicQuant is a multi-repo intelligence platform made of:
- intelligence generation systems
- editorial and knowledge systems
- user-facing delivery applications

Current production-facing repositories:
- `civicquant-telegram`: ingestion, extraction, triage, event processing, feed API
- `civicquant-frontend`: user-facing web product
- `civicquant-docs`: cross-platform intent and architecture source of truth

## Platform layers

### 1) Intelligence generation layer
Responsibilities:
- ingest raw observations
- normalize, extract, and score claims
- produce canonical event records

### 2) Interpretation and knowledge layer
Responsibilities:
- transform events into analysis
- maintain durable country intelligence structures
- maintain content relationships and taxonomy

### 3) Delivery layer
Responsibilities:
- render signals and analysis to users
- provide country and market interfaces
- enforce entitlement and user workflow boundaries

## Architectural principles
- event-level records are canonical downstream units for feed/reporting
- semantic meaning is stable across repos through shared terminology
- app responsibilities are explicit; avoid overlapping ownership
- cross-platform semantics are documented centrally before implementation diverges
