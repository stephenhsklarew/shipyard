---
dun:
  id: FEAT-004
  depends_on:
    - helix.prd
---
# Feature Specification: FEAT-004 — Runtime Telemetry

**Feature ID**: FEAT-004
**Status**: Draft
**Priority**: P1
**Owner**: Stephen

## Overview

This feature implements PRD requirements P1-1 (runtime healthcheck) and P1-2 (usage metric collection). It bridges the gap between GitHub-observable state (code, CI, deployments) and production reality (is the app actually running and being used?). Without runtime telemetry, Shipyard cannot distinguish a successfully deployed app that's broken from one that's healthy, or a healthy app that's used from one that's drifting.

## Problem Statement

- **Current situation**: GitHub knows that a deployment succeeded, but it cannot tell you whether the deployed app is actually responding to requests or has active users. Builders discover broken production apps days after failure because there's no automated check. Apps deployed with zero users run indefinitely because "deployed" looks the same as "deployed and valuable" in GitHub's deployment history.
- **Pain points**: A builder with 8 deployed apps must manually visit each production URL or check monitoring dashboards individually to assess health and usage. Without this step, the portfolio view shows all 8 as "deployed" — hiding the 2 that are broken and the 3 that have no users.
- **Desired outcome**: Shipyard pings each app's declared healthcheck endpoint and reads its usage metric during each sync cycle, feeding these runtime signals into the maturity rules engine to distinguish `rough_waters`, `drifting`, and `active_routes`.

## Requirements

### Functional Requirements

1. FR-1: The system must send an HTTP GET request to each app's declared `healthcheck_url` during each sync cycle
2. FR-2: The system must classify healthcheck results as: `healthy` (HTTP 200), `unhealthy` (any non-200 HTTP response), `timeout` (no response within configured timeout), or `unreachable` (DNS failure or connection refused)
3. FR-3: The system must implement a configurable strike policy for healthcheck failures: an app is marked unhealthy only after N consecutive failures across separate sync cycles (default N=3). This prevents transient failures from triggering false stage transitions.
4. FR-4: The system must send an HTTP GET request to each app's declared usage metric endpoint and parse the JSON response to extract the numeric usage value
5. FR-5: The system must compare the extracted usage value against the app's declared `minimum_active_threshold` to determine adoption status (at_threshold, below_threshold)
6. FR-6: The system must store healthcheck results and usage metric values with timestamps in the portfolio database
7. FR-7: If no healthcheck URL is declared in the manifest, the system must skip health evaluation for that app and note "healthcheck not configured" in the detail view
8. FR-8: If no usage metric endpoint is declared, the system must skip usage evaluation; the maturity engine treats usage as unknown (rules depending on usage are skipped per FEAT-003 FR-7)
9. FR-9: The system must handle non-JSON responses, malformed JSON, and missing expected keys gracefully — logging the error and marking the metric as "collection failed" for that cycle

### Non-Functional Requirements

- **Performance**: Healthcheck ping must complete within 5 seconds (configurable timeout); usage metric fetch must complete within 10 seconds
- **Concurrency**: The system must ping healthcheck endpoints concurrently (up to 10 concurrent requests) to keep total telemetry collection within 30 seconds for 50 apps
- **Reliability**: A single app's healthcheck or usage endpoint failure must not block or delay collection for other apps
- **Security**: The system must not send credentials or sensitive headers to healthcheck/usage endpoints unless explicitly configured per app

## User Stories

- [US-007 — Builder sees app health status](../user-stories/US-007-health-status.md) [TODO: create story]
- [US-008 — Builder sees app usage level](../user-stories/US-008-usage-level.md) [TODO: create story]

## Edge Cases and Error Handling

- **Healthcheck URL returns redirect (3xx)**: Follow up to 3 redirects; if the final response is 200, treat as healthy
- **Healthcheck behind authentication**: If the endpoint returns 401/403, mark as "healthcheck requires auth" (not "unhealthy") and surface in detail view
- **Usage endpoint returns negative number**: Treat as zero — negative usage is not meaningful
- **Usage endpoint returns non-numeric value**: Mark as "collection failed" with the raw response logged for debugging
- **App temporarily offline for maintenance**: The 3-strike policy prevents a planned brief outage from immediately triggering "Rough Waters"
- **Healthcheck URL changes**: If the manifest is updated with a new healthcheck URL, reset the strike counter for the new endpoint
- **DNS resolution failure**: Classify as `unreachable` and count toward the strike counter

## Success Metrics

- Healthcheck pings complete for 100% of apps with declared healthcheck URLs within one sync cycle
- False "unhealthy" rate (apps marked unhealthy when they're actually responding) <5%, measured by comparing Shipyard status to manual curl checks weekly
- Usage metric collection succeeds for >95% of apps with declared usage endpoints (excluding apps that are genuinely down)

## Constraints and Assumptions

- Healthcheck and usage endpoints are HTTP(S) endpoints accessible from the Shipyard server's network
- Healthcheck success is defined as HTTP 200 only (not 2xx range) to ensure apps implement proper health semantics
- Usage metric endpoint returns JSON with a numeric value; the specific key path is declared in the manifest
- The builder is responsible for implementing healthcheck and usage endpoints in their apps

## Dependencies

- **FEAT-001**: Manifest provides healthcheck_url, usage metric endpoint, and minimum_active_threshold declarations
- **FEAT-003**: Maturity rules engine consumes healthcheck and usage signals to compute `rough_waters`, `drifting`, and `active_routes` stages
- **PRD requirements**: Implements P1-1, P1-2

## Out of Scope

- **Deep monitoring** — response time measurement, error rate tracking, log aggregation, or distributed tracing
- **Alerting** — notifications when health degrades (this is P2-5 in the PRD, a separate feature)
- **Custom healthcheck logic** — running scripts or complex health evaluation beyond HTTP status code
- **Historical usage analytics** — trend analysis on usage metrics over time (related to P2-2 trend history)
- **Cost tracking from runtime signals** — correlating usage with infrastructure cost (this is P2-4)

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
