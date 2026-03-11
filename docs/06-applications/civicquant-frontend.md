# Application Role: civicquant-frontend
Status: Active
Last updated: 2026-03-11
Repository: `C:\Users\ciara\civicquant-frontend`

## Purpose
`civicquant-frontend` is the user-facing web application layer for CivicQuant.

## Responsibilities
- render platform intelligence into usable web workflows
- consume canonical backend feed API contracts
- provide responsive interaction patterns for desktop and mobile
- manage client state for filtering, pagination, and refresh behavior

## Inputs
- API payloads from backend services (currently feed events)
- environment configuration
- product taxonomy contracts from backend and central docs

## Outputs
- user-facing feed and intelligence interfaces
- interaction state transitions and navigation behavior

## Ownership boundaries
Owns:
- presentation, UX hierarchy, and client interaction patterns
- client data fetch orchestration and local view-model mapping
- accessibility and responsive behavior of web surfaces

Does not own:
- source ingestion, extraction, and ranking logic
- canonical event dedupe semantics
- backend topic canonicalization or ordering policy

## Relationship to rest of platform
- primary current user delivery surface
- relies on backend canonical event outputs and central product IA
- will evolve to support analysis, countries, and market tools as platform expands

## Expected evolution
- move from feed-centric UX to full multi-pillar navigation
- integrate premium analysis and country intelligence interfaces
- later integrate market dashboard workflows

## Local docs that remain in this repo
- frontend setup/build/test procedures
- component and state implementation notes
- UI-specific testing and release notes
- framework/tooling decisions
