---
dun:
  id: FEAT-005
  depends_on:
    - helix.prd
---
# Feature Specification: FEAT-005 — Fleet Control Panel UI

**Feature ID**: FEAT-005
**Status**: Draft
**Priority**: P0
**Owner**: Stephen

## Overview

This feature implements PRD requirements P0-4 (fleet overview UI), P0-6 (per-app detail view), P1-4 (action queue view), and FR-12 through FR-16. It is the primary interface through which builders interact with their portfolio. The UI surfaces computed maturity, actionable alerts, and evidence trails — transforming raw signals into decision-ready views.

## Problem Statement

- **Current situation**: Portfolio information is fragmented across GitHub repos, CI dashboards, deployment logs, and manual spreadsheets. There is no single screen where a builder can see every app's status. The builder must visit 5+ different interfaces to assemble a complete picture.
- **Pain points**: Monday morning "fleet check" takes 2-4 hours because the builder opens each repo, checks Actions, checks deployments, visits production URLs, and updates a spreadsheet. Even after this effort, the picture is incomplete — some apps are missed, some statuses are wrong, and the information goes stale within days.
- **Desired outcome**: A single web interface where the builder sees every app's computed maturity, health, and usage at a glance, can drill into any app for a full evidence trail, and sees an action queue of apps needing attention — all auto-refreshed on each sync cycle.

## Requirements

### Functional Requirements

1. FR-1: The Fleet Overview must display a table of all managed apps with columns: app name, owner, computed stage (with Shipyard stage name), health status (healthy/unhealthy/unknown), usage status (active/below threshold/unknown), last activity date, priority, and recommended action
2. FR-2: The Fleet Overview table must be sortable by any column (ascending/descending)
3. FR-3: The Fleet Overview must include a stage funnel visualization showing the count of apps in each maturity stage, ordered from `blueprints` to `active_routes` (plus `anchored` and `decommissioned` shown separately)
4. FR-4: The Fleet Overview must support filtering by: maturity stage, owner, health status (healthy/unhealthy/unknown), priority (high/medium/low), and a free-text search on app name
5. FR-5: The per-app detail view must display: full manifest contents, all collected GitHub signals with timestamps (commits, workflow runs, deployments), computed stage with the determining rule name and the signal values that matched, and a direct link to the GitHub repo
6. FR-6: The per-app detail view must show stage history as a timeline if trend history (P2-2) is implemented; otherwise show current and previous stage
7. FR-7: The per-app detail view must support manual override: a button/form to set the stage manually with a required reason text field
8. FR-8: The Action Queue view must display apps needing attention, sorted by priority: (1) apps in `rough_waters` (production health issues), (2) apps in `anchored` (stalled), (3) apps in `drifting` (deployed but unused), (4) apps in `sea_trials` with all tests passing (ready to deploy)
9. FR-9: Each action queue entry must show: app name, current stage, how long in current stage, the specific issue, and a suggested next action
10. FR-10: The UI must auto-refresh all views when a sync cycle completes, without requiring manual page reload
11. FR-11: The UI must display the last sync timestamp and sync status (success, partial failure, in progress) in a persistent header/footer

### Non-Functional Requirements

- **Performance**: Fleet Overview must render within 2 seconds for a portfolio of 50 apps
- **Responsiveness**: The UI must be usable on screens from 1280px width (laptop) to 2560px width (external monitor); mobile is not required for Phase 1
- **Accessibility**: All interactive elements must be keyboard-navigable; color-coded status indicators must have accompanying text labels (not color-only)
- **Reliability**: The UI must gracefully handle a failed sync by showing the last successful data with a "data may be stale" warning

## User Stories

- [US-009 — Builder reviews fleet on Monday morning](../user-stories/US-009-fleet-review.md) [TODO: create story]
- [US-010 — Builder drills into a troubled app](../user-stories/US-010-app-drilldown.md) [TODO: create story]
- [US-011 — Builder works through action queue](../user-stories/US-011-action-queue.md) [TODO: create story]

## Edge Cases and Error Handling

- **Empty portfolio**: No apps ingested yet — display a helpful onboarding message explaining how to add `.shipyard.yaml` to a repo, not a blank screen
- **All apps in same stage**: Stage funnel shows a single bar — still render the full funnel with zero-count stages to maintain context
- **Very long app name**: Truncate at 40 characters in the table with full name in tooltip and detail view
- **Sync in progress**: Show a subtle "syncing..." indicator; do not block the UI or show a loading spinner over existing data
- **Mixed signal availability**: Some apps have health data, others don't. Table cells must show "N/A" or "not configured" rather than empty cells, so the builder knows the difference between "unknown" and "healthy"

## Success Metrics

- Builder completes a full portfolio review (identify all apps needing attention) in <15 minutes using Fleet Overview + Action Queue
- Fleet Overview page load time <2 seconds for 50 apps (measured by time to first meaningful paint)
- 100% of computed stage transitions are visible in the UI within one sync cycle of the transition occurring

## Constraints and Assumptions

- Phase 1 targets desktop browsers only (Chrome, Firefox, Safari latest versions)
- The UI reads from the portfolio database populated by the sync engine — it does not make direct GitHub API calls
- Authentication/authorization for the Shipyard UI itself is deferred to Phase 2 (single-user assumed)

## Dependencies

- **FEAT-001**: Manifest ingestion provides app metadata for display
- **FEAT-002**: GitHub signal collection provides signals for the detail view evidence trail
- **FEAT-003**: Maturity rules engine provides computed stages and determining rules
- **FEAT-004** (P1): Runtime telemetry provides health and usage status columns
- **PRD requirements**: Implements P0-4, P0-6, P1-4, FR-12, FR-13, FR-14, FR-15, FR-16

## Out of Scope

- **Mobile-responsive layout** — the UI targets laptop/desktop screens only in Phase 1
- **User authentication/authorization** — single-user access assumed; multi-user with roles is deferred
- **Custom dashboard widgets** — the views are fixed in Phase 1; user-configurable dashboards are deferred
- **Export/reporting** — CSV export, PDF reports, or scheduled email digests are deferred
- **Dark mode** — a single theme is implemented; theme toggling is deferred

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
