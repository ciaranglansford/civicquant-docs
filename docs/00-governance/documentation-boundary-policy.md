# Documentation Boundary Policy
Status: Active
Last updated: 2026-03-11

## Purpose
Define what belongs in `civicquant-docs` versus what remains inside application repositories.

## Rule 1: Central docs own cross-platform intent
`civicquant-docs` is the source of truth for:
- business direction and user model
- product pillars and information architecture
- platform architecture and repository boundaries
- AI-system semantics and cross-repo data contracts
- canonical entities and content model definitions
- phased roadmap and architecture decisions

## Rule 2: Application repos own implementation detail
Each app repo owns:
- setup and run instructions
- local architecture and module internals
- operational runbooks and deployment notes
- test plans, execution logs, and troubleshooting notes

## Rule 3: Avoid copy-paste duplication
When a concept is cross-platform:
- document once in `civicquant-docs`
- link from app repos instead of duplicating full definitions

When a concept is app-local:
- keep full detail in the app repo
- add only a short boundary note in `civicquant-docs`

## Rule 4: Update sequence for cross-platform changes
For any change that affects product semantics, contracts, or boundaries:
1. update relevant central doc in `civicquant-docs`
2. update app-local implementation docs
3. record boundary-impact decision in `docs/08-decisions/` when needed

## Rule 5: Definition of done for architecture-impacting work
A cross-platform change is not complete unless:
- central docs are updated
- affected app docs are updated
- terminology and boundary ownership remain consistent

## Operational reference
- platform boundaries: `docs/03-platform/service-boundaries.md`
- repo strategy: `docs/03-platform/repo-strategy.md`
- application ownership docs: `docs/06-applications/`
