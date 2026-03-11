# Application Role: civicquant-telegram
Status: Active
Last updated: 2026-03-11
Repository: `C:\Users\ciara\civicquant-telegram`

## Purpose
`civicquant-telegram` is the intelligence ingestion, extraction, ranking, and event-processing system for CivicQuant.

## Responsibilities
- ingest source observations from Telegram listener pipeline
- normalize source text deterministically
- run schema-validated extraction workflows
- apply deterministic triage/routing and scoring calibration
- cluster observations into canonical events
- provide feed API output (`GET /api/feed/events`)
- run digest generation and publication workflows

## Inputs
- source bulletin payloads and metadata
- runtime configuration and scheduler triggers
- extraction model/provider responses

## Outputs
- raw messages and processing states
- extractions and routing decisions
- canonical events and entity mentions
- feed API event payloads
- published digest records

## Ownership boundaries
Owns:
- ingestion and extraction semantics
- canonical event formation
- deterministic scoring/triage behavior
- backend feed ordering and filtering semantics

Does not own:
- frontend presentation and UX state behavior
- global business strategy and monetization definitions
- country intelligence editorial policy (platform-level)

## Relationship to rest of platform
- supplies canonical event intelligence to user-facing surfaces
- acts as current core implementation for AI-system architecture
- exposes backend contracts consumed by `civicquant-frontend`

## Expected evolution
- expand enrichment/corroboration workflows
- support broader source ingestion beyond Telegram
- provide richer APIs for analysis and country intelligence products

## Local docs that remain in this repo
- runbooks and operations docs
- module/service-level architecture details
- deployment instructions
- test plans and implementation audits
