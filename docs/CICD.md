# CI/CD

## Pull-request gates

The CI workflow should run:

1. backend dependency installation;
2. backend pytest suite;
3. frontend dependency installation;
4. frontend production build;
5. secret and dependency checks when enabled.

## Workflow principles

- Pin action major versions or approved immutable references.
- Grant least-privilege repository permissions.
- Never echo secrets.
- Run unit and HTTP tests against a fresh environment.
- Build frontend independently from backend tests.
- Produce build artifacts only from passing runs.

## Deployment

- Use environment-specific backend and frontend configuration.
- Verify `/health` and catalogue endpoints after deployment.
- Keep API CORS configuration aligned with the deployed frontend origin.
- Document rollback for API, frontend, and configuration changes.
