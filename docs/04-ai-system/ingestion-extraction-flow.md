# Ingestion and Extraction Flow
Status: Active
Last updated: 2026-03-11

## Stage model

### Stage 1: Raw ingest
- capture source observations exactly as received
- enforce idempotency
- persist immutable source records

### Stage 2: Structural normalization
- deterministic cleanup for extraction stability
- no truth validation at this stage

### Stage 3: Claim extraction
- convert normalized text into structured reported-claim payloads
- enforce strict schema validation

### Stage 4: Deterministic post-processing
- canonicalize entities and key fields
- apply deterministic scoring and triage logic
- produce stable routing decisions

### Stage 5: Event clustering
- merge related observations into canonical evolving events

### Stage 6: Entity indexing
- maintain queryable links between events, messages, entities, and topics

### Stage 7: Deferred enrichment (evolving)
- selective corroboration and enrichment for chosen events

### Stage 8: Scheduled generation outputs
- produce digests and feed outputs from structured event-level data

## Contract outputs relevant to platform
- signal candidates and event records
- routing and triage metadata
- feed API outputs for frontend consumption

## Reprocessing principle
Derived layers are recomputable from raw source records.
Raw source records remain immutable.
