---
dun:
  id: FEAT-003
  depends_on:
    - helix.prd
---
# Feature Specification: FEAT-003 — Maturity Rules Engine

**Feature ID**: FEAT-003
**Status**: Draft
**Priority**: P0
**Owner**: Stephen

## Overview

This feature implements PRD requirement P0-3 (maturity computation) and FR-9 through FR-11. It is the intelligence core of Shipyard — the deterministic rules engine that transforms raw manifest declarations and GitHub signals into a computed lifecycle stage for each app. This is the primary differentiator: status is computed, not manually maintained.

## Problem Statement

- **Current situation**: App lifecycle stage is a manual label (in a spreadsheet or GitHub Project field) that the builder updates based on their memory of each app's state. There is no formal model connecting observed signals (CI passing, deployment exists, healthcheck status) to lifecycle stage.
- **Pain points**: Manual labels diverge from reality within days. A builder marks an app as "deployed" but doesn't notice the healthcheck started failing. Another app has passing CI and tests but nobody updates it to "ready to deploy." The lack of a rules-based model means status is always opinion, never evidence.
- **Desired outcome**: Each app's lifecycle stage is computed from a deterministic set of rules that evaluate manifest config against observed GitHub and runtime signals. The determining rule is logged and visible, so the builder can understand and trust (or override) any computed stage.

## Requirements

### Functional Requirements

1. FR-1: The system must implement the Shipyard maturity model with 9 stages: `blueprints`, `under_construction`, `dry_dock`, `sea_trials`, `rough_waters`, `drifting`, `active_routes`, `anchored`, `decommissioned`
2. FR-2: The system must evaluate rules in priority order against collected signals to determine stage:
   - `decommissioned`: manually set by user (not auto-computed)
   - `anchored`: any stage where no qualifying activity (commit, workflow run, deployment, or usage change) for >N days (configurable, default 14)
   - `rough_waters`: production deployment exists AND healthcheck fails (non-200 or timeout) — evaluated before adoption stages
   - `active_routes`: production deployment exists AND healthcheck passes AND usage metric >= declared threshold
   - `drifting`: production deployment exists AND healthcheck passes AND usage metric < declared threshold (or no usage metric declared and usage_required_for_maturity=true)
   - `sea_trials`: all required workflows pass AND all required tests pass AND no successful production deployment exists
   - `dry_dock`: code exists AND (required test workflow missing OR latest required test run failed)
   - `under_construction`: code exists AND CI workflows present AND required test workflows not yet passing
   - `blueprints`: manifest exists AND requirements_defined=true AND (no CI workflow found OR code footprint is minimal)
3. FR-3: The system must log the determining rule (rule name + signal values that matched) for every stage computation
4. FR-4: The system must support manual override: when a user sets a stage manually with a reason, the override persists until either (a) the user clears it, or (b) a qualifying signal change occurs that would move the app to a different computed stage
5. FR-5: The system must re-evaluate all apps on every sync cycle after signals are refreshed
6. FR-6: The system must detect stage transitions (stage changed since last computation) and record them with timestamp, previous stage, new stage, and determining rule
7. FR-7: If required signals are missing (e.g., healthcheck not configured, usage metric not declared), the system must skip rules that depend on those signals rather than treating missing data as failure
8. FR-8: The `anchored` evaluation must consider activity across all signal types: commits, workflow runs, deployments, healthcheck changes, and usage metric changes. A repo with only healthcheck pings but no other activity is still considered active if the healthcheck status changed.

### Non-Functional Requirements

- **Performance**: Maturity computation for a single app must complete in <100ms (excluding signal collection time)
- **Determinism**: Given the same set of signals, the rules engine must always produce the same stage — no randomness, no external state beyond the signals
- **Auditability**: Every stage computation must produce a structured log entry containing: app ID, computed stage, rule name, signal values evaluated, and timestamp
- **Correctness**: The engine must match expected stage for 100% of a defined test suite of 20+ signal combinations

## User Stories

- [US-005 — Builder understands why an app is in a given stage](../user-stories/US-005-stage-explanation.md) [TODO: create story]
- [US-006 — Builder overrides a computed stage](../user-stories/US-006-manual-override.md) [TODO: create story]

## Edge Cases and Error Handling

- **App with no CI and no deployment**: Only manifest and repo signals available — should compute to `blueprints` if requirements_defined=true, or remain "Unknown" if manifest is incomplete
- **Healthcheck timeout vs. failure**: Both HTTP error responses (5xx) and connection timeouts should be treated as healthcheck failure for rules evaluation. A 3-strike policy (P1-1 in PRD) may refine this, but the rules engine treats the input as a boolean: healthy or not
- **Usage metric returns zero**: Zero usage is a valid response — the app is deployed and the metric is reporting, but there are no users. This should compute to `drifting`, not `rough_waters`
- **App transitions backward**: An app in `active_routes` whose healthcheck starts failing must move to `rough_waters`. The engine must not assume stages only move forward.
- **Multiple rules could match**: The priority ordering in FR-2 ensures only one rule matches. If the evaluation order changes, document the new order as a breaking change.
- **Manual override conflicts with computed stage**: If a user overrides to `decommissioned` but the app is still receiving traffic, show both the override stage and what the computed stage would be

## Success Metrics

- 100% pass rate on the rules test suite (20+ signal combinations with expected stages)
- Stage computation matches manual audit for >90% of apps in a 15-app portfolio (measured weekly)
- Every stage transition has a logged determining rule (0% unattributed transitions)

## Constraints and Assumptions

- Rules are evaluated in a fixed priority order; there is no user-configurable rule customization in Phase 1
- The engine operates on a snapshot of signals collected during the current sync cycle — it does not make additional API calls
- The `decommissioned` stage is never auto-computed; it is always a manual action

## Dependencies

- **FEAT-001**: Manifest ingestion provides declared config (required workflows, environments, thresholds, gates)
- **FEAT-002**: GitHub signal collection provides observed signals (CI status, deployment status, commit activity)
- **FEAT-004** (P1): Runtime telemetry provides healthcheck and usage signals. Rules that depend on these signals are skipped when telemetry is not configured or not yet implemented.
- **PRD requirements**: Implements P0-3, FR-9, FR-10, FR-11

## Out of Scope

- **User-configurable rules** — custom rule definitions or rule ordering changes are deferred to a future phase
- **Machine learning-based stage prediction** — maturity is computed from deterministic rules, not predictive models
- **Cross-app rules** — rules that consider relationships between apps (e.g., "app A depends on app B being healthy") are deferred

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
