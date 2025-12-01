# Stages

Stages represent discrete phases in the lifecycle of a project or deployment (for example: `dev`, `staging`, `production`). Stages help teams control promotion, testing, and observability at each step.

## Common stages

- `dev` — local or developer environments for active development
- `qa` / `staging` — integration testing, QA validation, and user acceptance testing
- `production` — customer-facing live environment

## Stage characteristics

- **Config differences:** each stage has its own configuration (endpoints, credentials, feature flags).
- **Data policies:** test/staging may use anonymized or synthetic data; production uses real data.
- **Access controls:** restrict who can promote or deploy to sensitive stages.

## Promotion and deployment

- Use automated pipelines to promote artifacts from one stage to the next; avoid rebuilding between stages when reproducibility is required.
- Require approvals for promotion to critical stages (e.g., production).

## Testing and observability

- Run automated test suites in `staging` before promoting to `production`.
- Ensure logging, metrics, and alerting are enabled for all stages.

## Naming and conventions

- Keep stage names short and consistent across projects to simplify tooling (e.g., `dev`, `stg`, `prod`).
- Document stage-specific environment variables and endpoints in the workspace README.

## See also

- `Workspaces.md`
- `Projects.md`
