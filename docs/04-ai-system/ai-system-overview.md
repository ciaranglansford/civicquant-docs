# AI System Overview
Status: Active
Last updated: 2026-03-11

## Purpose
Describe the cross-platform intelligence generation architecture that powers Signals and downstream content.

## Current system role
The current AI-system implementation is primarily in `civicquant-telegram` and performs:
- raw ingest of source bulletins
- deterministic normalization
- schema-validated claim extraction
- deterministic scoring, triage, and event clustering
- feed-ready event query output

## Core semantic principles
- extraction captures reported claims, not confirmed facts
- confidence reflects extraction quality, not truth
- deterministic post-processing stabilizes model outputs
- event records are the canonical downstream unit for distribution

## Current major components
- ingest service and raw storage
- extraction pipeline (phase2 processing)
- deterministic triage and routing
- event manager and entity indexing
- feed query endpoint over canonical events

## Future expansion areas
- selective external corroboration and enrichment workflows
- richer analytical generation for premium outputs
- market-linking models that connect event intelligence to asset behavior
