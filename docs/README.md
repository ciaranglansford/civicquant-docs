# CivicQuant Documentation System
Status: Active
Last updated: 2026-03-11

## Purpose
`civicquant-docs` is the source of truth for CivicQuant cross-platform intent.

This docs system is designed to prevent local implementation decisions from drifting away from platform strategy.

## What lives here
- business direction and target users
- product model and information architecture
- platform and AI-system architecture
- canonical entities and content models
- application responsibility boundaries
- roadmap and cross-platform decisions (ADRs)

## What does not live here
- app-specific setup/run commands
- local module-level implementation notes
- deployment runbooks tied to a single repository
- low-level code troubleshooting

Those stay in each application repository.

## Directory map
- `docs/00-governance/`: audit records, documentation ownership rules
- `docs/01-business/`: vision, user segments, monetization
- `docs/02-product/`: pillars, IA, content model, user journeys
- `docs/03-platform/`: platform architecture, repo strategy, boundaries, terminology
- `docs/04-ai-system/`: ingestion, extraction, scoring, generation workflows
- `docs/05-data-model/`: canonical entities and core content schemas
- `docs/06-applications/`: application role docs by repository
- `docs/07-roadmap/`: phased development plan
- `docs/08-decisions/`: architecture decision records

## Reading paths
Backend and AI-system work:
1. `docs/03-platform/service-boundaries.md`
2. `docs/04-ai-system/ai-system-overview.md`
3. `docs/06-applications/civicquant-telegram.md`

Frontend product work:
1. `docs/02-product/information-architecture.md`
2. `docs/03-platform/service-boundaries.md`
3. `docs/06-applications/civicquant-frontend.md`

## Source repositories audited for this structure
- `C:\Users\ciara\civicquant-telegram`
- `C:\Users\ciara\civicquant-frontend`
- `C:\Users\ciara\civicquant-docs`
