# Repository Strategy
Status: Active
Last updated: 2026-03-11

## Goal
Keep platform intent centralized while allowing repository-specific implementation velocity.

## Repository roles

### civicquant-docs
Owns:
- business and product intent
- platform architecture and terminology
- application boundaries and roadmap
- architecture decision records

Does not own:
- executable implementation details
- app-local deployment/runbooks

### civicquant-telegram
Owns:
- ingestion and extraction runtime implementation
- deterministic triage and event pipeline logic
- feed API implementation and related tests
- operational jobs for processing and digest generation

Does not own:
- global business/product strategy docs
- frontend interaction design intent

### civicquant-frontend
Owns:
- web UI/UX implementation
- feed consumption and user interaction behavior
- client-side rendering and state patterns

Does not own:
- ingestion semantics or ranking logic
- backend canonical ordering/dedupe semantics

## Future repository model
Expected additional repositories may include:
- analysis/country authoring systems
- market dashboard and analytics services
- shared identity/entitlement services

Rule:
- new repos must get a responsibility doc under `docs/06-applications/` before major scope growth.
