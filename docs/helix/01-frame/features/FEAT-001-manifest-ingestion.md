---
dun:
  id: FEAT-001
  depends_on:
    - helix.prd
---
# Feature Specification: FEAT-001 — Manifest Ingestion

**Feature ID**: FEAT-001
**Status**: Draft
**Priority**: P0
**Owner**: Stephen

## Overview

This feature implements PRD requirements P0-1 (manifest ingestion) and FR-1 through FR-4. It is the foundational data layer — without manifest ingestion, Shipyard has no knowledge of which apps exist or what their declared configuration is. Every other feature depends on this one.

## Problem Statement

- **Current situation**: App metadata (name, owner, target stage, production URL, healthcheck endpoint) exists only in the builder's memory or scattered across spreadsheets. There is no machine-readable contract that an automated system can consume.
- **Pain points**: Builders must manually maintain and update app records. When a new app is created, it is forgotten until someone remembers to add it to the tracking sheet. Stale metadata (wrong URLs, outdated owners) leads to incorrect portfolio assessments.
- **Desired outcome**: Every managed app declares its identity and operational contract in a `.shipyard.yaml` file that Shipyard ingests automatically — eliminating manual data entry and ensuring metadata is version-controlled alongside the code.

## Requirements

### Functional Requirements

1. FR-1: The system must fetch `.shipyard.yaml` from the default branch of each configured GitHub repo via the GitHub Contents API
2. FR-2: The system must parse the manifest YAML and extract all declared fields: `app` (name, owner, category, description), `maturity` (target_stage, current_override, business_status, priority), `signals` (repo.default_branch, ci.required_workflows, deployment.environments, deployment.production_url, telemetry.healthcheck_url, telemetry.usage_metric, telemetry.minimum_active_threshold), `gates` (requirements_defined, code_exists, tests_required, deployment_required, usage_required_for_maturity), and `links`
3. FR-3: The system must validate each manifest against a versioned JSON Schema (v1) and record any validation errors
4. FR-4: If a manifest is missing from a repo, the system must mark that repo as "unmanaged" and exclude it from maturity computation (but optionally display it in a separate "unmanaged repos" list)
5. FR-5: If a manifest is present but unparseable (invalid YAML or schema validation failure), the system must mark the app as "Unknown" with the specific error message and continue processing other repos
6. FR-6: The system must store the parsed manifest in the portfolio database, updating on each sync cycle if the manifest has changed (detected by comparing content hash)
7. FR-7: The system must support manifest schema versioning starting at `v1`, with the version declared in the manifest's top-level `version` field

### Non-Functional Requirements

- **Performance**: Manifest fetch and parse for a single repo must complete in <2 seconds (excluding network latency to GitHub API)
- **Reliability**: A failure to fetch or parse one repo's manifest must not prevent processing of remaining repos in the sync batch
- **Data Integrity**: The stored manifest must be byte-for-byte reproducible from the source file — no silent field dropping or type coercion

## User Stories

- [US-001 — Builder adds manifest to repo](../user-stories/US-001-add-manifest.md) [TODO: create story]
- [US-002 — Builder fixes invalid manifest](../user-stories/US-002-fix-manifest.md) [TODO: create story]

## Edge Cases and Error Handling

- **Repo archived or deleted**: If a previously tracked repo returns 404 from GitHub API, mark the app as "repo missing" and retain last known manifest data for 30 days before purging
- **Manifest with unknown fields**: The system must ignore unknown top-level keys (forward compatibility) but warn in the app detail view
- **Empty manifest file**: Treat as a schema validation error — the file exists but contains no valid configuration
- **Rate limit during fetch**: If the GitHub API returns 429, queue the repo for retry in the next sync cycle and log the rate-limit reset timestamp
- **Very large manifest**: Reject manifests >64KB (GitHub Contents API limit for single-file fetch) and surface an error

## Success Metrics

- 100% of repos with a valid `.shipyard.yaml` are ingested within one sync cycle
- <1% manifest parse failure rate for repos with syntactically correct YAML
- Schema validation errors are surfaced within 15 minutes of a broken manifest being pushed

## Constraints and Assumptions

- GitHub Contents API is the only supported manifest fetch mechanism (no local filesystem or S3)
- The manifest file must be named exactly `.shipyard.yaml` (not `.shipyard.yml` or `shipyard.yaml`)
- Manifest schema v1 is the only supported version at launch

## Dependencies

- **External services**: GitHub REST API v3 — Contents endpoint (`GET /repos/{owner}/{repo}/contents/.shipyard.yaml`)
- **PRD requirements**: Implements P0-1, FR-1, FR-2, FR-3, FR-4

## Out of Scope

- **Manifest generation CLI** — a tool to scaffold `.shipyard.yaml` in a repo is useful but belongs in a separate feature
- **Monorepo support** — multiple manifests per repo (for monorepos with multiple apps) is deferred
- **Non-GitHub sources** — GitLab, Bitbucket, or local filesystem manifest sources are not supported in Phase 1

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
