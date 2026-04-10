# Shipyard

**AI App Portfolio Control Plane**

Shipyard is a GitHub-native control plane that reads repo-level maturity contracts and operational signals to track every AI app from blueprint to active usage.

## Overview

Shipyard helps you manage and monitor the lifecycle of all your AI-generated applications through a unified control panel. It uses GitHub as the source of truth for engineering state and computes app maturity from codebase configuration plus live signals.

## Maturity Stages

| Stage | Shipyard Name | Description |
|-------|--------------|-------------|
| Requirements only | Blueprints | Initial planning and requirements |
| In development | Under Construction | Active coding in progress |
| Built not tested | Dry Dock | Code exists but untested |
| Tested not deployed | Sea Trials | Validated but not yet live |
| Deployed unhealthy | Rough Waters | Live but experiencing issues |
| Deployed no usage | Drifting | Live but no active users |
| Deployed active | Active Routes | Live with real usage |
| Stalled | Anchored | No recent progress |
| Retired | Decommissioned | End of life |

## Architecture

- **Repo Contract**: Each managed app contains a `.shipyard.yaml` manifest
- **GitHub Ingestion**: Reads repo contents, Actions workflows, and deployments
- **Rules Engine**: Computes maturity stage from declared metadata + observed signals
- **Control Panel UI**: Portfolio views for fleet oversight and decision support

## Getting Started

See the `/seed` folder for the original product vision and design rationale.

## License

MIT
