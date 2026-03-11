# Documentation Audit Summary
Date: 2026-03-11
Scope: `civicquant-docs`, `civicquant-telegram`, `civicquant-frontend`

## Objective
Audit current documentation and code-adjacent architecture context before centralizing docs in `civicquant-docs`.

## Reusable documentation and decisions
1. Telegram pipeline architecture and semantics are strong and reusable for platform AI-system docs.
Source:
- `civicquant-telegram/README.md`
- `civicquant-telegram/docs/01-overview/ARCHITECTURE.md`
- `civicquant-telegram/docs/02-flows/DATA_FLOW.md`
- `civicquant-telegram/docs/03-interfaces/schemas_and_storage_model.md`

2. High-value semantic rules are already explicit and should be preserved platform-wide.
Preserve:
- raw messages are immutable source-of-record observations
- extraction captures reported claims, not confirmed facts
- confidence reflects extraction certainty, not truth
- event clusters are the downstream unit for feed/reporting

3. Feed API decisions are mature and reusable for app boundary docs.
Source:
- `civicquant-telegram/docs/feed-api/03-decisions.md`
- `civicquant-telegram/docs/feed-api/06-handoff.md`
Preserve:
- canonical source is `events`
- backend owns ordering/filtering
- cursor pagination contract
- timezone-aware ISO output (`Z`) and deterministic ordering

4. Frontend feed UX and boundary decisions are usable for application responsibility docs.
Source:
- `civicquant-frontend/docs/feed/01-plan.md`
- `civicquant-frontend/docs/feed/03-decisions.md`
- `civicquant-frontend/docs/feed/06-handoff.md`
Preserve:
- frontend consumes feed API only
- frontend does not own semantic dedupe/ranking
- responsive single-codebase strategy is acceptable for current scope

## Conflicts and outdated documentation
1. Conflict: frontend docs state backend feed endpoint is missing.
Files:
- `civicquant-frontend/docs/feed/01-plan.md`
- `civicquant-frontend/docs/feed/03-decisions.md`
- `civicquant-frontend/docs/feed/06-handoff.md`
Actual state:
- endpoint exists in `civicquant-telegram/app/routers/feed.py`
Normalized decision:
- `/api/feed/events` is implemented and remains the frontend feed contract.

2. Conflict: frontend docs mention temporary non-ISO event time contract.
Actual state:
- backend feed query emits ISO-8601 UTC strings in `app/services/feed_query.py`.
Normalized decision:
- ISO-8601 UTC (`...Z`) is the contract; compatibility parsing is local frontend resilience only.

3. Outdated: legacy architecture note marks extraction as stubbed.
File:
- `civicquant-telegram/docs/01-overview/architecture_overview.md`
Normalized decision:
- phase2 extraction is implemented with strict schema validation and deterministic downstream processing.

4. Broken central docs state in `civicquant-docs`.
Findings:
- `docs/01-business/vision.md` contains prompt text instead of curated documentation
- multiple files are empty (`docs/03-platform/platform-overview.md`, `docs/04-ai-system/ai-system-overview.md`, `docs/06-applications/*.md`)
- terminology drift exists (`News Post`, `Country Insight`) vs platform terminology (`Expanded Context`, `Country Intelligence`)

## Missing central docs before this consolidation
- monetization model as a dedicated doc
- information architecture and user journeys docs
- canonical entities model
- explicit repo strategy and service boundaries
- application role docs with ownership boundaries
- roadmap phases in one normalized source
- ADR establishing docs ownership model

## Central docs vs repo-local docs split
Central (`civicquant-docs`) should own:
- product, platform, and architecture intent
- canonical terminology and entities
- repository role boundaries and integration contracts
- cross-platform roadmap and ADRs

Repo-local should own:
- run/setup instructions
- local technical architecture and module design
- test plans and execution logs
- deployment and operations runbooks

## Normalized terminology adopted
- `Signal`: short, high-signal event update
- `Expanded Context`: factual context layer between signal and analysis
- `Analysis`: investor-focused interpretation
- `Country Intelligence`: durable country investor knowledge layer
- `Event`: canonical clustered observation unit
- `Feed Event`: public event representation from canonical event records

Deprecated terms in central docs:
- `News Post` (replace with `Expanded Context`)
- `Country Insight` (replace with `Country Intelligence Entry`)
