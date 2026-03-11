# ADR-001: Central Cross-Platform Documentation Repository
Date: 2026-03-11
Status: Accepted

## Context
CivicQuant is evolving as a multi-repo platform. Documentation was split across repos with overlap, drift, and missing cross-platform ownership boundaries.

## Decision
Adopt `civicquant-docs` as the central source of truth for:
- business and product intent
- platform architecture and boundaries
- AI-system semantics that span repos
- canonical entities and terminology
- roadmap and architecture decisions

Keep app-specific implementation detail inside each application repository.

## Consequences
Positive:
- reduces cross-repo drift
- improves onboarding and cross-team alignment
- clarifies where to update docs for platform-impact changes

Tradeoffs:
- requires disciplined updates in two places for boundary-impacting changes
- needs active ownership to keep central docs current

## Implementation notes
- boundary policy is defined in `docs/00-governance/documentation-boundary-policy.md`
- application boundaries are defined in `docs/03-platform/service-boundaries.md`
