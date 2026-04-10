---
dun:
  id: FEAT-002
  depends_on:
    - helix.prd
---
# Feature Specification: FEAT-002 — GitHub Signal Collection

**Feature ID**: FEAT-002
**Status**: Draft
**Priority**: P0
**Owner**: Stephen

## Overview

This feature implements PRD requirements P0-2 (GitHub signal collection) and FR-5 through FR-8. It is the evidence layer — it collects the observed facts from GitHub that the maturity rules engine (FEAT-003) uses to compute lifecycle stage. Without these signals, maturity computation would rely solely on manifest declarations, which represent intent not reality.

## Problem Statement

- **Current situation**: Builders must manually check each repo's Actions tab, deployment history, and commit log to understand an app's engineering state. This information exists in GitHub but is scattered across multiple API surfaces and UI pages.
- **Pain points**: Checking CI status, deployment state, and recent activity for 15+ repos takes 1-2 hours. Important signals (a failing CI workflow, a stale deployment) are missed because they require clicking into each repo individually.
- **Desired outcome**: Shipyard automatically collects repo activity, CI/CD status, and deployment state from GitHub APIs during each sync cycle, making this evidence available to the rules engine and visible in the app detail view.

## Requirements

### Functional Requirements

1. FR-1: The system must authenticate with GitHub using a configured token (GitHub App installation token or personal access token) with repo, actions, and deployments read permissions
2. FR-2: The system must collect per repo: existence confirmation, default branch name, latest commit SHA on default branch, latest commit date, and a code presence indicator (repository is not empty)
3. FR-3: The system must collect per required workflow declared in the manifest: whether the workflow YAML file exists in `.github/workflows/`, the latest run's conclusion (success, failure, cancelled, skipped), and the latest run's timestamp
4. FR-4: The system must collect per declared environment: latest deployment status (success, failure, in_progress, queued), deployment creator, deployed commit SHA, deployment URL (if set), and deployment timestamp
5. FR-5: The system must store all collected signals in the portfolio database with timestamps, creating a time-series of signal snapshots
6. FR-6: The system must handle GitHub API errors (401, 403, 404, 422, 500) gracefully per repo without failing the entire sync batch
7. FR-7: The system must track GitHub API rate limit consumption and surface remaining quota in the UI or logs
8. FR-8: The system must support conditional requests (ETags / If-Modified-Since) to minimize API calls for repos with no changes since last sync

### Non-Functional Requirements

- **Performance**: Signal collection for a single repo must complete in <5 seconds (excluding rate-limit waits)
- **API Budget**: Full sync of 50 repos must consume <500 GitHub API requests (target: 8-10 requests per repo with conditional request optimization)
- **Reliability**: Transient GitHub API errors (5xx) must be retried once with exponential backoff before marking the signal as "collection failed"
- **Freshness**: Signals must be no older than one sync interval (default 15 minutes) under normal operating conditions

## User Stories

- [US-003 — Builder views CI status for an app](../user-stories/US-003-view-ci-status.md) [TODO: create story]
- [US-004 — Builder views deployment history](../user-stories/US-004-view-deployments.md) [TODO: create story]

## Edge Cases and Error Handling

- **Repo with no Actions workflows**: Signal collection for workflows returns empty set; maturity engine treats this as "no CI" rather than an error
- **Repo with workflows but no runs**: Workflow file exists but has never been triggered; report workflow as "present, never run"
- **Deployment to undeclared environment**: GitHub may have deployments to environments not listed in the manifest; collect but flag as "undeclared environment" in the detail view
- **Token permission insufficient**: If the token lacks actions or deployments scope, surface a clear error per repo ("missing permission: actions") rather than a generic 403
- **Renamed or transferred repo**: If a previously tracked repo returns a redirect (301), follow the redirect and update the stored repo URL
- **Secondary rate limit (abuse detection)**: GitHub may throttle requests even within the rate limit; implement a minimum 100ms delay between requests per repo

## Success Metrics

- 100% of declared signals (workflows, environments) are collected for repos where the GitHub API returns 200
- <2% signal collection failure rate per sync cycle under normal GitHub API conditions
- API budget stays within 500 requests per sync cycle for a 50-repo portfolio

## Constraints and Assumptions

- GitHub REST API v3 is the only supported API (GraphQL API is not used in Phase 1)
- Only GitHub Actions workflows are supported as CI signals (Jenkins, CircleCI, etc. are deferred)
- Only GitHub Deployments API is supported for deployment signals (external deployment tracking is deferred)

## Dependencies

- **FEAT-001**: Manifest ingestion must provide the list of repos and their declared required workflows and environments
- **External services**: GitHub REST API v3 — Repos, Actions/Workflows, Actions/Runs, Deployments, and Contents endpoints
- **PRD requirements**: Implements P0-2, FR-5, FR-6, FR-7, FR-8

## Out of Scope

- **Webhook-based real-time updates** — Phase 1 uses polling (scheduled sync), not GitHub webhooks
- **Commit-level analysis** — collecting individual commit messages, diffs, or contributor statistics
- **Pull request status** — PR review state and merge status are not collected in Phase 1
- **Non-GitHub CI/CD systems** — Jenkins, CircleCI, GitLab CI signals are not supported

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
