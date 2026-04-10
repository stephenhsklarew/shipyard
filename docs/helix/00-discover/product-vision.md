# Product Vision

## Mission Statement

Shipyard gives AI app builders a single control plane that reads each repo's maturity contract and live GitHub signals to show which apps are blueprints, which are launched, and which are delivering real value — replacing manual spreadsheets and guesswork with computed portfolio intelligence.

## Positioning

For solo AI builders and small engineering teams who manage a growing portfolio of AI-generated applications,
Shipyard is a GitHub-native portfolio control plane that automatically computes each app's lifecycle maturity from repo-level configuration and operational signals.
Unlike manually maintained GitHub Projects boards or spreadsheets, Shipyard derives maturity state from machine-readable manifests and live data — so status never goes stale.

## Vision

Every AI app in the builder's portfolio has a single computed identity that reflects its true lifecycle state — from initial blueprint through active production usage. Builders open Shipyard and immediately see which apps are delivering value, which are stalled, which are deployed but drifting without users, and which should be retired. Decisions about what to push forward, fix, or decommission happen in minutes instead of hours of manual review. The portfolio is always current because the source of truth lives in each repo's `.shipyard.yaml` manifest combined with GitHub's own deployment and workflow signals.

**North Star**: Every AI app's maturity is continuously computed from code, config, and runtime signals — no human has to manually update status for the portfolio to stay accurate.

## User Experience

Stephen opens Shipyard on Monday morning. The Fleet Overview shows 14 apps across his portfolio. Three are flagged: QuietDiet moved from "Sea Trials" to "Active Routes" over the weekend after its weekly active users crossed the threshold of 25. MindfulMoment has been in "Dry Dock" for 18 days with no CI workflow passing — it's marked "Anchored." A third app, FocusFlow, is deployed to production but its healthcheck started failing Friday night — it's in "Rough Waters."

Stephen clicks FocusFlow to see the evidence trail: last successful deployment was Thursday, the `/api/health` endpoint returned a 503 starting at 11:47pm Friday, and the last commit was 6 days ago. He clicks through to the repo, fixes the issue, and within 15 minutes Shipyard's next sync cycle moves FocusFlow back to "Drifting" (healthy but below the usage threshold).

He then checks the "Launch Readiness" view to see which apps could move to production next. Two apps have passing CI, passing tests, but no deployment — they're in "Sea Trials." He prioritizes the higher strategic-value one for deployment this week.

## Target Market

| Attribute | Description |
|-----------|-------------|
| Who | Solo AI builders and small teams (1-5 engineers) managing 5-50 AI-generated applications, where each app lives in its own GitHub repo |
| Pain | Cannot answer "which of my apps are actually deployed, healthy, and used?" without manually checking each repo, CI pipeline, and production environment individually |
| Current Solution | Manual tracking via GitHub Projects boards, Notion databases, or spreadsheets — updated sporadically and usually stale within a week |
| Why They Switch | The portfolio grows faster than manual tracking can keep up; a deployed-but-broken app or a built-but-never-deployed app goes unnoticed for weeks, wasting both compute cost and opportunity |

## Key Value Propositions

| Value Proposition | Customer Benefit |
|-------------------|------------------|
| Computed maturity from `.shipyard.yaml` manifests + GitHub signals | App status is always current — no manual updates required, so builders trust the data and act on it |
| Four-dimensional status model (delivery, operability, adoption, portfolio) | Builders distinguish "deployed but unused" from "deployed and valuable" — enabling retire-or-invest decisions that a single status field cannot support |
| GitHub-native architecture with scheduled sync | Zero new infrastructure for builders who already use GitHub — works with existing repos, Actions, and deployments without changing workflows |
| Actionable fleet views (stalled, drifting, rough waters) | Builders spend time fixing problems and shipping apps instead of discovering which apps have problems |

## Success Definition

| Metric | Target |
|--------|--------|
| Portfolio accuracy | >90% of apps have a computed maturity stage that matches their actual state, measured by weekly manual audit of a 10-app sample |
| Time-to-awareness | Builder discovers a production health regression within 30 minutes of Shipyard's sync cycle, measured by comparing healthcheck failure timestamp to Shipyard alert timestamp |
| Manual status updates | <10% of maturity stage transitions require manual override, measured by ratio of auto-computed vs. manually-overridden stage changes per month |
| Portfolio coverage | 100% of repos with a `.shipyard.yaml` manifest are ingested and displayed within one sync cycle (default: 15 minutes) |

## Why Now

The number of AI-generated applications per builder is growing rapidly as coding agents (Cursor, Claude Code, GitHub Copilot Workspace) can now scaffold and implement bounded apps in hours. A single builder who produced 2-3 apps per quarter in 2024 may now have 10-20 in various states by mid-2026. GitHub already exposes the signals needed to compute maturity — repo contents API, Actions workflow runs, deployment status, and repository metadata — but no tool assembles these signals into a portfolio-level maturity view. The gap between "apps being built" and "apps being tracked" widens every month. Builders who don't close this gap will accumulate deployed-but-forgotten apps that cost money, pose security risks, and represent unrealized product value.

## Review Checklist

- [x] Mission statement is specific — names the user, the problem, and the approach
- [x] Positioning statement differentiates from the current alternative
- [x] Vision describes a desired end state, not a feature list
- [x] North star is a single measurable sentence
- [x] User experience section describes a concrete scenario, not abstract benefits
- [x] Target market identifies specific pain points and switching triggers
- [x] Value propositions map to customer benefits, not internal capabilities
- [x] Success metrics are measurable and time-bound
- [x] Why Now section names a specific change, not a vague opportunity
- [x] No implementation details (technology choices, architecture) — those belong in design
