# XtremeIdiots Portal - Repository Func
[![Build and Test](https://github.com/frasermolyneux/portal-repository-func/actions/workflows/build-and-test.yml/badge.svg)](https://github.com/frasermolyneux/portal-repository-func/actions/workflows/build-and-test.yml)
[![Code Quality](https://github.com/frasermolyneux/portal-repository-func/actions/workflows/codequality.yml/badge.svg)](https://github.com/frasermolyneux/portal-repository-func/actions/workflows/codequality.yml)
[![Copilot Setup Steps](https://github.com/frasermolyneux/portal-repository-func/actions/workflows/copilot-setup-steps.yml/badge.svg)](https://github.com/frasermolyneux/portal-repository-func/actions/workflows/copilot-setup-steps.yml)
[![Dependabot Auto-Merge](https://github.com/frasermolyneux/portal-repository-func/actions/workflows/dependabot-automerge.yml/badge.svg)](https://github.com/frasermolyneux/portal-repository-func/actions/workflows/dependabot-automerge.yml)
[![Deploy Dev](https://github.com/frasermolyneux/portal-repository-func/actions/workflows/deploy-dev.yml/badge.svg)](https://github.com/frasermolyneux/portal-repository-func/actions/workflows/deploy-dev.yml)
[![Deploy Prd](https://github.com/frasermolyneux/portal-repository-func/actions/workflows/deploy-prd.yml/badge.svg)](https://github.com/frasermolyneux/portal-repository-func/actions/workflows/deploy-prd.yml)
[![Destroy Development](https://github.com/frasermolyneux/portal-repository-func/actions/workflows/destroy-development.yml/badge.svg)](https://github.com/frasermolyneux/portal-repository-func/actions/workflows/destroy-development.yml)
[![Destroy Environment](https://github.com/frasermolyneux/portal-repository-func/actions/workflows/destroy-environment.yml/badge.svg)](https://github.com/frasermolyneux/portal-repository-func/actions/workflows/destroy-environment.yml)
[![PR Verify](https://github.com/frasermolyneux/portal-repository-func/actions/workflows/pr-verify.yml/badge.svg)](https://github.com/frasermolyneux/portal-repository-func/actions/workflows/pr-verify.yml)

## Documentation
* [Development Workflows](/docs/development-workflows.md) - Branch strategy, CI/CD triggers, and deployment flows

## Overview
Azure Functions isolated app (.NET 11) that keeps XtremeIdiots Portal repository data fresh. Timer and HTTP-triggered jobs prune historical chat/events/stats, rebuild map popularity, snapshot live server telemetry, and synchronize ban/log file metadata across Call of Duty and Insurgency servers. Integrates the Repository, Servers Integration, and GeoLocation API clients, enriching live player data with geo lookups while emitting Application Insights telemetry and caching frequent lookups.

## Retention execution

The Repository V1 client accepts `TeamSpeak3` server records. This workload does
not enumerate or process game servers; its existing retention and reconciliation
jobs remain unchanged. They do not time-prune voice sessions, which remain until
profile erasure.

Game-server events retain 30 days and are pruned every 15 minutes. Unlocked chat
retains six months; locked messages are preserved. Other retention schedules and
periods remain unchanged.

Siege Mode maintenance runs every 15 minutes to finalize expired sessions and
release temporary baseline membership. It prunes ended sessions and their events,
checks and actions after 365 days. Session reads and action claims enforce expiry
independently of the maintenance schedule.

Retention jobs share bounded continuation: the Repository API commits small
batches and returns HTTP 202 while work may remain. Each Function makes at most
five requests, reports pending progress at that limit, and resumes on its next
scheduled invocation. Failed API results fail the invocation instead of logging
success. Deploy the compatible Repository API before these Functions.

## Contributing
Please read the [contributing](CONTRIBUTING.md) guidance; this is a learning and development project.

## Security
Please read the [security](SECURITY.md) guidance; I am always open to security feedback through email or opening an issue.
