# Development Workflows

Target: Engineers working on portal-repository-func (function app). Covers branch strategy, CI/CD triggers, and typical development flows.

## Branch Strategy & Triggers

### Feature development

On pushes to `feature/**`, `bugfix/**` and `hotfix/**`, **build-and-test.yml** runs `feature-build-and-test` for changes under `src/**` and plans Development changes under `terraform/**`. It does not deploy or supply the PR check.

### Pull requests

**pr-verify.yml** listens for source events (`opened`, `synchronize`, `reopened`, `ready_for_review`). **pr-controls.yml** listens for label additions and calls the same jobs only for eligible controls. Keeping separate workflows prevents a label event from replacing the required source check suite. The following matrix applies to non-draft PRs, including `copilot/*` branches.

| Event | Build and report | Development | Production |
| --- | --- | --- | --- |
| Source, no `deploy-dev` | Required `build-and-test` and test summary | Plan after build success | Plan after build success only if `run-prd-plan` is present |
| Source with `deploy-dev` | Required `build-and-test` and test summary | Plan, apply and deploy after build success, except for Dependabot | Plan after build success only if `run-prd-plan` is present |
| Add `deploy-dev` | Separate build for the same-run artifact, no source check or summary | Plan, apply and deploy after build success | None, even if `run-prd-plan` is present |
| Add `run-prd-plan` | Verify existing source validation only | None, even if `deploy-dev` is present | Plan only after verification succeeds |
| Other label additions or any removal | None | None | None |

Drafts and `deploy-dev` additions on Dependabot PRs do no work. Label removals trigger neither workflow. Other label additions may show skipped PR Controls jobs, never a replacement `build-and-test` check.

The read-only `verify-pr-validation` job requires a successful `build-and-test` on the latest source run's latest attempt for the same PR head and tested merge SHA. It waits up to 15 minutes for missing or in-progress validation. A deployment build, older success, draft, skipped job or failed attempt does not qualify. If the merge changed, revalidate the PR before requesting a plan.

To retry a label-requested Production plan, choose **Re-run all jobs** in PR Controls. A partial retry that reuses an earlier attempt's verification fails before Terraform.

After acquiring the Production slot, both source and label runs recheck that the PR is open, not a draft, still labelled `run-prd-plan` and on the same head and tested merge. If GitHub cannot confirm these conditions, the plan fails before Terraform. Removing the label starts no work but invalidates a queued plan while the label is absent.

Label runs have separate concurrency groups so they cannot replace queued source runs. Environment jobs queue behind the shared Development and Production locks without cancelling active writes.

### Main Branch on merge
- **deploy-prd.yml**: Pushes to `main` changing `src/**` or `terraform/**` enter the change-aware Development → Production pipeline. CI and documentation changes alone do not enqueue deployments.

### Scheduled & On-Demand
- **codequality.yml**: SonarCloud analysis and DevOps Secure Scanning on non-draft PR source events targeting `main`, pushes to `main` and Mondays at 01:45 UTC
- **deploy-prd.yml**: Manual promotion through Development and Production, or weekly Production maintenance on Wednesdays at 04:00 UTC (skips Development)
- **deploy-dev.yml**: Manual dispatch
  - Build → Dev plan/apply → Deploy Dev
- **destroy-development.yml**: Daily teardown at 23:10 UTC or manual dispatch. Development is ephemeral; a plan does not restore it.
- **destroy-environment.yml**: Manual destroy for the selected environment

## Standard Developer Flow

### Local Development
```bash
# Standard validation sequence
cd src/XtremeIdiots.Portal.Repository.App
dotnet clean
dotnet build
dotnet test --filter "FullyQualifiedName!~IntegrationTests"
```

### Feature Branch → PR → Merge Flow

```mermaid
graph TD
    A[Create feature branch] --> B[Make commits]
    B --> C{Push to feature/bugfix/hotfix}
    C --> D[build-and-test runs]
    D --> E[Open PR to main]
    E --> F[Source validation and selected plans]
    F --> K[Review and required checks]
    K --> L[Merge PR]
    L --> M{Source or Terraform changed?}
    M -->|Yes| N[Change-aware promotion through Dev to Prd]
    M -->|No| O[No deployment]
```

## Copilot Agent Flow

- Use the [same PR controls](#pull-requests) as other branches. The Development plan is automatic on non-draft source events unless `deploy-dev` selects deployment.
- Setup requirements are defined in **copilot-setup-steps.yml** (runtime-only .NET SDK 11.0.101; repository checkout and restore are left to the agent)

## Composite Actions (frasermolyneux/actions)

- **dotnet-func-ci**: Build and test function app
- **terraform-plan** / **terraform-plan-and-apply**: Init, plan, and optionally apply
- **deploy-function-app**: Deploy Azure Function App

## Environment Secrets

OIDC authentication uses GitHub environment variables (not secrets):
- `AZURE_CLIENT_ID`: Service principal app ID
- `AZURE_TENANT_ID`: Azure AD tenant
- `AZURE_SUBSCRIPTION_ID`: Target subscription

Defined in **Development** and **Production** environments within GitHub repository settings.
