# Agent Workflows

## Requirements to implementation

1. `solution-architect`: turn requirements and acceptance criteria into an implementation map.
2. `backend-engineer` or `frontend-engineer`: implement the affected layer.
3. `qa-engineer`: execute targeted and full validation.
4. `security-reviewer`: validate input, secret, CORS, logging, and dependency boundaries.
5. `release-manager`: confirm deployment and rollback readiness.

## Backend change

Use `/backend-feature`.

- inspect route, service, model, and tests;
- preserve the `/api/products` contract;
- update public HTTP tests;
- run targeted pytest and the full suite.

## Frontend change

Use `/frontend-feature`.

- inspect state, API, loading, error, and UI;
- preserve URL encoding and the `isMounted` guard;
- run the Vite build;
- verify browser behavior when tooling is available.

## API contract change

Use `/api-change`.

- identify old and new contracts;
- identify frontend impact;
- update Pydantic and FastAPI surfaces;
- update tests and documentation;
- state compatibility and migration decisions.

## Review and release

Use `/security-review`, `/testing`, and `/release-readiness`.

The change may proceed only when test evidence is complete, security findings are resolved or explicitly accepted, and rollback or no-regression behavior is documented.
