# Scoring and Ranking Model
Status: Active
Last updated: 2026-03-11

## Purpose
Define how AI-system scoring should be interpreted and used by downstream product layers.

## Current semantics
- raw model impact score is retained for traceability
- deterministic calibrated score drives operational triage/routing behavior
- score bands and rule triggers are deterministic and auditable

## Non-negotiable interpretation rules
- impact score is significance signal under reported-claim semantics
- impact score is not a factual confidence score
- confidence is extraction quality confidence, not truth confidence

## Downstream usage
Current:
- event triage and routing
- feed prioritization inputs
- digest/report candidate selection

Future:
- analysis prioritization queues
- premium monitoring thresholds
- market dashboard alerting inputs

## Governance expectation
Scoring changes that alter downstream behavior require:
- update to this central doc
- update to app-local implementation docs and tests
- decision note in `docs/08-decisions/` when behavior changes materially
