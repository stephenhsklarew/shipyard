---
dun:
  id: FEAT-006
  depends_on:
    - helix.prd
---
# Feature Specification: FEAT-006 — Scheduled Sync Engine

**Feature ID**: FEAT-006
**Status**: Draft
**Priority**: P0
**Owner**: Stephen

## Overview

This feature implements PRD requirement P0-5 (scheduled sync) and FR-17 through FR-20. The sync engine is the orchestrator that ties together manifest ingestion (FEAT-001), GitHub signal collection (FEAT-002), runtime telemetry (FEAT-004), and maturity computation (FEAT-003) into a periodic automated cycle. Without it, the portfolio requires manual refresh — defeating the core value proposition of always-current status.

## Problem Statement

- **Current situation**: Any portfolio tracking the builder does is a point-in-time snapshot that goes stale immediately. Even if all the data sources exist (GitHub APIs, healthcheck endpoints), there is no automated process that periodically assembles them into a coherent portfolio view.
- **Pain points**: The builder must remember to check the portfolio. Between checks, apps can break, deployments can fail, and usage can drop to zero without any system noticing. The information exists but is not being collected.
- **Desired outcome**: A sync engine runs on a configurable interval (default 15 minutes), orchestrating the full pipeline: discover repos, ingest manifests, collect GitHub signals, ping health/usage endpoints, recompute maturity stages, and update the portfolio database — all without human intervention.

## Requirements

### Functional Requirements

1. FR-1: The sync engine must run on a configurable interval (default: 15 minutes, minimum: 5 minutes, maximum: 24 hours)
2. FR-2: Each sync cycle must execute these steps in order: (1) enumerate repos from configured GitHub user/organization, (2) fetch and parse manifests from repos with `.shipyard.yaml`, (3) collect GitHub signals for each managed repo, (4) collect runtime telemetry for each app with declared endpoints, (5) recompute maturity stage for all apps, (6) persist all results to the portfolio database
3. FR-3: The sync engine must enumerate repos by querying the GitHub API for all repos belonging to the configured user or organization, filtering to only those with a `.shipyard.yaml` file
4. FR-4: The sync engine must handle partial failures gracefully: if signal collection fails for one repo, continue with remaining repos and mark the failed repo's signals as "stale" with the error reason
5. FR-5: The sync engine must track and log per-cycle metrics: total repos scanned, repos with manifests found, signals collected successfully, signals failed, maturity stages computed, total API calls made, cycle duration
6. FR-6: The sync engine must respect GitHub API rate limits by checking the `X-RateLimit-Remaining` header and pausing sync if remaining quota drops below a safety threshold (default: 100 requests remaining)
7. FR-7: The sync engine must implement conditional requests (ETags / If-None-Match) for manifest and signal endpoints to minimize unnecessary API calls
8. FR-8: The sync engine must support manual trigger: the builder can initiate a sync cycle outside the scheduled interval via the UI
9. FR-9: The sync engine must prevent concurrent execution: if a cycle is still running when the next scheduled trigger fires, skip the new trigger and log a warning
10. FR-10: The sync engine must surface its status (idle, running, last completed, last error) to the UI for display in the status bar

### Non-Functional Requirements

- **Performance**: A full sync cycle for 50 repos must complete within 5 minutes under normal conditions
- **Reliability**: The sync engine must recover from crashes: if the process restarts, the next scheduled sync must execute normally without requiring manual intervention
- **Observability**: Each sync cycle must produce a structured log summary with: start time, end time, duration, repos processed, errors encountered, API calls consumed
- **Resource efficiency**: The sync engine must not consume more than 500 GitHub API requests per cycle for a 50-repo portfolio

## User Stories

- [US-012 — Builder configures sync interval](../user-stories/US-012-configure-sync.md) [TODO: create story]
- [US-013 — Builder triggers manual sync](../user-stories/US-013-manual-sync.md) [TODO: create story]

## Edge Cases and Error Handling

- **GitHub API outage**: If GitHub returns 5xx for all requests, log the failure, mark the cycle as "failed," and retry on the next scheduled interval — do not enter a tight retry loop
- **Rate limit exhausted mid-cycle**: Pause processing, log the rate-limit reset time, and resume with remaining repos on the next cycle. Partially completed data is committed to the database.
- **New repo added between cycles**: The repo is discovered on the next enumerate step; there is no real-time webhook trigger in Phase 1
- **Repo removed from GitHub**: The enumerate step returns fewer repos; previously tracked repos not found in the enumerate result are marked as "repo missing" (not deleted from the database)
- **Sync takes longer than interval**: The concurrency guard (FR-9) prevents overlap; the skipped trigger is logged. If syncs consistently exceed the interval, surface a warning suggesting the builder increase the interval or reduce portfolio size
- **Database connection lost during sync**: The cycle fails; data already written in the current cycle is retained. Next cycle starts fresh.
- **Clock skew / timezone issues**: All timestamps must be stored and compared in UTC

## Success Metrics

- 100% of scheduled sync cycles execute within 60 seconds of their scheduled time (excluding rate-limit pauses)
- <5% of sync cycles result in partial failure (at least one repo failed)
- Full sync for 50 repos completes within 5 minutes in 95% of cycles

## Constraints and Assumptions

- The sync engine runs as a single process (no distributed scheduling in Phase 1)
- GitHub API rate limit of 5,000 requests/hour is the binding constraint for portfolio size
- The builder configures which GitHub user or organization to sync via an environment variable or config file

## Dependencies

- **FEAT-001**: Sync engine calls manifest ingestion for each repo
- **FEAT-002**: Sync engine calls GitHub signal collection for each managed repo
- **FEAT-003**: Sync engine triggers maturity computation after all signals are collected
- **FEAT-004** (P1): Sync engine calls runtime telemetry collection for each app with declared endpoints
- **PRD requirements**: Implements P0-5, FR-17, FR-18, FR-19, FR-20

## Out of Scope

- **Webhook-based real-time sync** — push-based updates via GitHub webhooks are deferred; Phase 1 is polling only
- **Distributed sync** — running sync across multiple worker processes or machines
- **Per-repo sync scheduling** — different sync intervals for different repos (all repos sync together)
- **Historical sync cycle analytics** — trend analysis on sync performance over time

## Review Checklist

- [x] Overview connects this feature to a specific PRD requirement
- [x] Problem statement describes what exists now and what is broken — not just what is wanted
- [x] Every functional requirement is testable — you can write an assertion for it
- [x] Non-functional requirements have specific numeric targets, not "must be fast"
- [x] Edge cases cover realistic failure scenarios, not just happy paths
- [x] Success metrics are specific to this feature, not product-level metrics
- [x] Dependencies reference real artifact IDs (FEAT-XXX, external APIs)
- [x] Out of scope excludes things someone might reasonably assume are in scope
- [x] No implementation details ("use X library", "create Y table") — specify WHAT not HOW
- [x] Feature is consistent with governing PRD requirements
- [x] No `[NEEDS CLARIFICATION]` markers remain unresolved for P0 features
