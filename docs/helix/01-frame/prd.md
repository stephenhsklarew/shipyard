---
dun:
  id: helix.prd
---
# Product Requirements Document

## Summary

Shipyard is a GitHub-native portfolio control plane for AI app builders who manage multiple AI-generated applications across GitHub repos. It solves the problem of portfolio blindness — builders cannot answer "which of my 10-50 apps are actually deployed, healthy, and delivering value?" without hours of manual checking. Shipyard reads a `.shipyard.yaml` manifest from each repo, combines it with live GitHub signals (commits, workflow runs, deployments), and optionally pings runtime health/usage endpoints to compute each app's lifecycle maturity stage automatically. The control panel surfaces fleet-level views: what's active, what's stalled, what's drifting without users, and what should be retired. Success is measured by >90% portfolio accuracy (computed stage matches actual state) and <10% of stage transitions requiring manual override.

## Problem and Goals

### Problem

AI builders using coding agents now produce applications faster than they can track them. A builder with 15 apps across GitHub repos currently spends 2-4 hours per week manually checking each repo's CI status, deployment state, and production health to understand their portfolio. Despite this effort, 40-60% of portfolio status information is stale within a week because manual spreadsheets and GitHub Projects boards are updated sporadically. The consequences are concrete: deployed apps with failing healthchecks go unnoticed for days, apps with passing tests but no deployment path sit in limbo for weeks, and apps consuming cloud resources with zero users run indefinitely because no one notices they're drifting.

### Goals

1. **Builders can see the true maturity of every app without manual checking** — each app's lifecycle stage (blueprints through active routes) is computed from repo config, GitHub signals, and optional runtime telemetry
2. **Stalled and drifting apps surface automatically** — apps stuck in a stage too long or deployed without users are flagged without human intervention
3. **Portfolio decisions happen in minutes, not hours** — builders can prioritize what to push forward, fix, or retire from a single fleet view
4. **Status never goes stale** — maturity is recomputed on every sync cycle, so the portfolio is always current

### Success Metrics

| Metric | Target | Measurement Method |
|--------|--------|--------------------|
| Portfolio accuracy | >90% of apps have correct computed stage | Weekly manual audit of 10-app sample comparing Shipyard stage to actual state |
| Manual override rate | <10% of stage transitions are manual | Ratio of auto-computed vs. manually-overridden stage changes tracked in app database per month |
| Time-to-awareness for regressions | <30 minutes after sync | Delta between healthcheck failure timestamp and Shipyard alert timestamp, logged per incident |
| Portfolio coverage | 100% of manifested repos ingested per cycle | Count of repos with `.shipyard.yaml` vs. repos displayed in Shipyard, checked each sync cycle |
| Time spent on portfolio review | <15 minutes/week (down from 2-4 hours) | Self-reported weekly time survey after 4 weeks of usage |

### Non-Goals

- **Not a CI/CD system** — Shipyard reads GitHub Actions status but does not run builds, tests, or deployments. Builders keep their existing CI/CD pipelines.
- **Not a full observability platform** — Shipyard pings healthcheck endpoints and reads a usage metric, but does not replace Grafana, Datadog, or OpenTelemetry collectors for deep monitoring.
- **Not a project management tool** — Shipyard tracks maturity state, not tasks, sprints, or issue backlogs. It complements tools like Linear or GitHub Issues.
- **Not a multi-tenant SaaS in Phase 1** — the initial version serves a single builder's GitHub account. Multi-user and organization support are deferred.
- **Not an automated remediation engine** — Shipyard surfaces problems and recommends actions but does not auto-fix failing healthchecks or auto-deploy stalled apps.

Deferred items tracked in `docs/helix/parking-lot.md`.

## Users and Scope

### Primary Persona: Stephen — Solo AI App Builder

**Role**: Technical founder / solo engineer building AI-powered applications
**Goals**: Maintain a clear picture of 15-30 AI apps at various lifecycle stages; quickly decide which apps to advance, fix, or retire; avoid wasting time and money on forgotten deployments
**Pain Points**: Loses track of app status within a week of last manual review; discovers broken production apps days after failure; has 5+ apps with passing tests that were never deployed because there was no system to flag them as ready; spends Monday mornings doing a manual "fleet check" instead of building

### Secondary Persona: Jamie — Small Team Engineering Lead

**Role**: Engineering lead managing a team of 3-5 developers each producing AI apps
**Goals**: See which team member's apps are progressing, which are blocked, and where to allocate engineering effort next
**Pain Points**: No single view across all team repos; relies on standup reports that are incomplete; cannot distinguish "deployed and healthy" from "deployed and used" without asking each developer

## Requirements

### Must Have (P0)

1. **P0-1: Manifest ingestion** — The system must read `.shipyard.yaml` from each configured GitHub repo and parse declared metadata (app name, owner, target stage, production URL, healthcheck URL, usage metric, usage threshold, required workflows, required environments)
2. **P0-2: GitHub signal collection** — The system must read from GitHub APIs: repo existence, default branch, latest commits, Actions workflow presence, latest workflow run status per required workflow, deployment status per declared environment
3. **P0-3: Maturity computation** — The system must compute a lifecycle stage for each app by evaluating manifest declarations against observed GitHub signals using a deterministic rules engine
4. **P0-4: Fleet overview UI** — The system must display all ingested apps in a single view showing: app name, owner, computed stage, health status, usage status, last activity date, and recommended action
5. **P0-5: Scheduled sync** — The system must run a sync cycle on a configurable interval (default 15 minutes) that re-ingests manifests, re-reads GitHub signals, and recomputes maturity for all apps
6. **P0-6: Per-app detail view** — The system must provide a drill-down view for each app showing: manifest contents, all collected GitHub signals with timestamps, computed stage with the rule that determined it, and a link to the GitHub repo

### Should Have (P1)

1. **P1-1: Runtime healthcheck** — The system must ping each app's declared healthcheck URL during sync and incorporate the result (up/down/timeout) into maturity computation
2. **P1-2: Usage metric collection** — The system must read a declared usage metric endpoint from each deployed app and compare the value against the app's declared threshold to determine adoption status
3. **P1-3: Stalled app detection** — The system must flag apps that have been in the same stage for longer than a configurable threshold (default: 14 days) with no qualifying activity
4. **P1-4: Action queue view** — The system must display a prioritized list of apps needing attention, sorted by: unhealthy production apps first, then stalled apps, then drifting apps, then apps with no deployment path
5. **P1-5: Manual override** — The system must allow the user to manually set an app's stage with a reason, overriding the computed value until the next qualifying signal change

### Nice to Have (P2)

1. **P2-1: Portfolio scoring** — The system should compute a composite score per app: strategic value + delivery maturity + usage evidence + health confidence - risk
2. **P2-2: Trend history** — The system should store daily snapshots of each app's maturity stage and display a timeline showing stage transitions over time
3. **P2-3: Retire candidates view** — The system should surface apps matching retire criteria: deployed with zero usage for >30 days, or no commits for >90 days with no active users
4. **P2-4: Cost tracking** — The system should accept a declared monthly cost per app and surface total portfolio cost, cost of drifting apps, and cost of unhealthy apps
5. **P2-5: Notification alerts** — The system should send notifications (email or webhook) when an app transitions to "Rough Waters" or "Anchored" status

## Functional Requirements

### Manifest System

- FR-1: The system must fetch `.shipyard.yaml` from the default branch of each configured repo via the GitHub Contents API
- FR-2: The manifest schema must support: `app` (name, owner, category, description), `maturity` (target_stage, current_override, business_status, priority), `signals` (repo, ci, deployment, telemetry sections), `gates` (boolean flags for requirements_defined, code_exists, tests_required, deployment_required, usage_required_for_maturity), and `links`
- FR-3: If a manifest is missing or unparseable, the system must mark the app as "Unknown" with an error message and continue processing other repos
- FR-4: The system must validate manifests against the schema and surface validation errors in the app detail view

### GitHub Signal Collection

- FR-5: The system must authenticate via GitHub App or OAuth token to access repository, workflow, and deployment APIs
- FR-6: The system must collect per repo: existence, default branch, latest commit SHA and date, file count (as a proxy for "code exists")
- FR-7: The system must collect per declared required workflow: workflow file exists, latest run status (success/failure/pending), latest run timestamp
- FR-8: The system must collect per declared environment: latest deployment status (success/failure/pending), deployment URL, deployed commit SHA, deployment timestamp

### Maturity Rules Engine

- FR-9: The system must evaluate the following rules in order to determine stage:
  - `blueprints`: manifest exists, requirements_defined=true, but no CI workflow found or code footprint is minimal
  - `under_construction`: code exists, CI workflows present, but required test workflows not yet passing
  - `dry_dock`: code exists but required test workflow missing or latest required test run failed
  - `sea_trials`: all required workflows pass, but no successful deployment to a declared production environment
  - `rough_waters`: production deployment exists but healthcheck fails or returns non-200
  - `drifting`: production deployment exists, healthcheck passes, but usage metric is below declared threshold
  - `active_routes`: production deployment exists, healthcheck passes, usage metric meets or exceeds threshold
  - `anchored`: any stage where no qualifying activity (commit, workflow run, deployment, or usage change) has occurred for >14 days (configurable)
  - `decommissioned`: manually set by user; not auto-computed
- FR-10: If a manual override is set, the system must use the override stage and display "(manual)" next to it until a qualifying signal change clears it
- FR-11: The system must log the rule that determined each app's stage and make it visible in the detail view

### Control Panel UI

- FR-12: Fleet Overview must display a table of all apps sortable by: name, owner, stage, health, usage, last activity, priority
- FR-13: Fleet Overview must display a stage funnel visualization showing count of apps per maturity stage
- FR-14: Per-app detail view must show: manifest contents, all collected signals with timestamps, computed stage with determining rule, stage history (if P2-2 is implemented), and a direct link to the GitHub repo
- FR-15: The UI must support filtering by: stage, owner, health status, priority
- FR-16: The UI must auto-refresh on each completed sync cycle

### Sync Engine

- FR-17: The sync engine must enumerate all repos from a configured GitHub user or organization
- FR-18: The sync engine must skip repos without a `.shipyard.yaml` file (configurable: either skip silently or show as "unmanaged")
- FR-19: The sync engine must complete a full cycle for 50 repos within 5 minutes
- FR-20: The sync engine must handle GitHub API rate limits gracefully by implementing exponential backoff and surfacing rate-limit status in the UI

## Acceptance Test Sketches

| Requirement | Scenario | Input | Expected Output |
|-------------|----------|-------|-----------------|
| P0-1 | Manifest ingestion from repo | Repo `quietdiet` has `.shipyard.yaml` with `app.name: quietdiet`, `maturity.target_stage: active_routes`, `signals.deployment.production_url: https://quietdiet.ai` | App appears in fleet overview with name "quietdiet", target stage "active_routes", production URL populated |
| P0-2 | GitHub signal collection | Repo has GitHub Actions workflow `ci.yml` with latest run status "success" at 2026-04-09T14:00Z | App detail view shows CI workflow "ci" with status "success" and timestamp "2026-04-09T14:00Z" |
| P0-3 | Maturity computation — sea_trials | Manifest declares `deployment.environments: [production]`, all required workflows pass, but no production deployment exists in GitHub | App's computed stage is "Sea Trials" |
| P0-3 | Maturity computation — drifting | Production deployment exists, healthcheck returns 200, but usage metric (WAU=3) is below threshold (25) | App's computed stage is "Drifting" |
| P0-4 | Fleet overview display | 3 apps ingested: one in active_routes, one in dry_dock, one in drifting | Fleet overview shows 3 rows with correct stage labels, stage funnel shows 1 in each stage |
| P0-5 | Scheduled sync | Sync interval set to 15 minutes, app's CI changes from failing to passing between syncs | After next sync, app's stage recomputes from "Dry Dock" to "Sea Trials" (assuming deployment is pending) |
| P0-6 | Detail view evidence trail | App has healthcheck failing since 2026-04-08 | Detail view shows healthcheck status "down" with timestamp, determining rule "rough_waters: healthcheck non-200", link to repo |
| P1-5 | Manual override | User sets app stage to "decommissioned" with reason "shutting down" | App shows stage "Decommissioned (manual)" until user clears override |

## Technical Context

- **Language/Runtime**: Python 3.12+
- **Web Framework**: FastAPI for API routes, Jinja2 or HTMX for server-rendered UI (ADR pending)
- **Database**: PostgreSQL 16 for portfolio data, sync snapshots, and stage history
- **GitHub Integration**: PyGitHub or `httpx` against GitHub REST API v3; authenticate via GitHub App installation token or personal access token
- **Task Scheduling**: APScheduler or Celery Beat for periodic sync cycles
- **Frontend**: Server-rendered with HTMX for interactivity, or a lightweight React/Next.js SPA (ADR pending — see Open Questions)
- **Healthcheck Client**: `httpx` with configurable timeout (default 5s) for runtime health pings
- **Hosting**: Single-server deployment initially (Railway, Render, or self-hosted VPS)

Note: Frontend framework choice (server-rendered vs. SPA) requires an ADR. See Open Questions.

## Constraints, Assumptions, Dependencies

### Constraints

- **Technical**: GitHub REST API rate limit of 5,000 requests/hour for authenticated requests; sync cycle must stay within this budget for portfolios up to 50 repos
- **Technical**: Healthcheck and usage endpoints must be publicly accessible or accessible from the Shipyard server's network
- **Business**: Single developer building Phase 1; scope must be achievable in 1-2 focused weeks
- **Legal/Compliance**: No user data beyond GitHub metadata and declared manifest contents is stored; no PII collection

### Assumptions

- Each managed app has its own GitHub repo (monorepo support is deferred)
- The builder is willing to add a `.shipyard.yaml` file to each repo they want tracked
- GitHub Actions is the CI/CD system (other CI systems are deferred)
- Apps that declare a healthcheck URL expose an endpoint that returns HTTP 200 when healthy
- Apps that declare a usage metric expose a JSON endpoint returning `{ "value": <number> }`

### Dependencies

- GitHub REST API v3 (repos, contents, actions/workflows, actions/runs, deployments)
- PostgreSQL 16 instance (local or managed)
- Python 3.12+ runtime environment

## Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| GitHub API rate limits exceeded during sync of large portfolios | Medium | High — sync fails, portfolio goes stale | Pre-calculate API calls per repo (est. 8-10), cap portfolio at 50 repos for Phase 1, implement conditional requests (If-Modified-Since) to reduce calls |
| Manifest schema changes break existing repos | Medium | Medium — apps show as "Unknown" | Version the manifest schema (start at v1), validate with schema versioning, provide migration guidance |
| Healthcheck endpoints unreliable or slow | High | Medium — false "Rough Waters" alerts | Use 3-strike policy: mark unhealthy only after 3 consecutive failed pings across separate sync cycles; configurable timeout (default 5s) |
| Builder doesn't add manifests to all repos | Medium | Low — unmanaged repos are invisible | Show "unmanaged repos" count in fleet overview; provide a CLI tool or GitHub Action that scaffolds `.shipyard.yaml` |
| Maturity rules produce incorrect stage | Medium | High — builder loses trust in computed status | Log determining rule for every stage computation; make rules visible and overrideable; track manual override rate as a quality signal |

## Open Questions

- [ ] **Frontend architecture**: Server-rendered (HTMX/Jinja2) vs. SPA (Next.js/React)? Trade-off is build speed vs. interactivity richness. — blocks UI implementation, ask Stephen
- [ ] **GitHub App vs. PAT authentication**: GitHub App provides finer permissions and higher rate limits but is more complex to set up. — blocks GitHub integration, ask Stephen
- [ ] **Usage metric endpoint contract**: Should we standardize on `GET /api/shipyard/metrics` returning `{ "weekly_active_users": N }`, or support flexible metric names declared in the manifest? — blocks P1-2 implementation, ask Stephen
- [ ] **Multi-org support**: Should the sync engine support multiple GitHub organizations or only a single user account in Phase 1? — blocks sync engine scope, ask Stephen

## Success Criteria

- A builder with 15+ apps can open Shipyard and immediately identify which apps are healthy and used, which are stalled, and which are drifting — without checking any other tool
- An app whose CI breaks transitions from its current stage to the appropriate degraded stage within one sync cycle (15 minutes) without human intervention
- A newly deployed app with passing healthcheck and usage above threshold automatically reaches "Active Routes" stage without manual status update
- The builder spends less than 15 minutes per week on portfolio review (down from 2-4 hours of manual checking)

## Review Checklist

- [x] Summary works as a standalone 1-pager — someone can decide whether to read the rest
- [x] Problem statement describes a specific failure mode with concrete cost
- [x] Goals are outcomes, not activities ("users can X" not "we build Y")
- [x] Success metrics have numeric targets and named measurement methods
- [x] Non-goals exclude things a reasonable person might assume are in scope
- [x] Personas have specific pain points, not generic descriptions
- [x] P0 requirements are necessary for launch — removing any one makes the product unusable
- [x] P1/P2 requirements are correctly prioritized relative to each other
- [x] Every P0 requirement has an acceptance test sketch
- [x] Functional requirements are testable — each can be verified with specific inputs and expected outputs
- [x] Technical context names specific versions and interfaces, not vague technology areas
- [x] Risks have concrete mitigations ("we do X"), not vague strategies ("we monitor")
- [x] Open questions name who can answer and what is blocked
- [x] No contradictions between requirements sections
- [x] PRD is consistent with the governing product vision
