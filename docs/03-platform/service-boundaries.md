# Service and Responsibility Boundaries
Status: Active
Last updated: 2026-03-11

## Purpose
Define platform-level ownership boundaries for current applications.

## Boundary matrix

### civicquant-telegram
Purpose:
- intelligence ingestion and event-processing system

Owns:
- raw message capture and normalization
- extraction and deterministic post-processing
- event clustering and entity indexing
- feed event query API (`GET /api/feed/events`)

Should not own:
- frontend rendering concerns
- frontend state merge or UI sorting rules
- product-level editorial layout decisions

Inputs:
- source messages from Telegram listener
- runtime config and scheduled job triggers

Outputs:
- canonical event and extraction records
- feed API responses
- digest publication records

### civicquant-frontend
Purpose:
- user-facing web platform

Owns:
- feed and content presentation
- interaction patterns, filtering controls, and responsive behavior
- client state orchestration for API consumption

Should not own:
- ingestion/extraction semantics
- canonical event dedupe/ranking logic
- source-of-truth topic taxonomy definitions

Inputs:
- feed API responses
- environment and client configuration

Outputs:
- user-facing event and intelligence experiences
- client telemetry and UX behavior

## Cross-service contract rules
- backend owns canonical ordering/filtering semantics
- frontend preserves backend ordering for fetched sets
- topic taxonomy follows backend canonical values
- event time contract is ISO-8601 UTC from backend API

## Documentation linkage
Detailed implementation remains local:
- `civicquant-telegram/docs/`
- `civicquant-frontend/docs/`

This document owns boundary intent, not runbook detail.
