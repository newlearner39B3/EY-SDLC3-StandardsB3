# Reliance Digital SDLC Level 3 Standards

## 1. Lifecycle model

Every change follows these gates:

1. **Discover:** capture customer/store value and affected actors.
2. **Define:** write observable acceptance criteria and a traceable issue.
3. **Design:** identify backend, frontend, API, data, security, and test impact.
4. **Implement:** preserve existing boundaries and contracts.
5. **Verify:** run focused tests, full relevant suites, builds, and security checks.
6. **Review:** complete code, API, security, and release readiness checks.
7. **Release:** deploy only when the workflow passes and rollback is understood.
8. **Operate:** monitor errors and usage appropriate to the deployed environment.
9. **Improve:** turn defects and operational findings into regression coverage.

## 2. Requirements and traceability

- Record a problem statement, expected behavior, acceptance criteria, and non-functional constraints.
- Trace implementation and tests to the issue or work item.
- Do not combine unrelated enhancements in one change.
- Treat API contract changes as compatibility decisions, not incidental implementation details.

## 3. Architecture

The current application has one HTTP boundary and two executable processes:

```text
React/Vite UI
    -> frontend/src/api.js
    -> FastAPI route
    -> product service
    -> Pydantic model / in-memory collection
```

Rules:

- Route functions parse input and map domain outcomes to HTTP responses.
- Services own product selection and filtering.
- Pydantic models own response validation.
- The module-level `_PRODUCTS` collection is the only current persistence implementation.
- Frontend API construction belongs in `api.js`.
- React view and async state belongs in `App.jsx`.

Cross-layer changes require updated route, service, model, frontend, test, and documentation surfaces where applicable.

## 4. Coding standards

### Python

- Run Python 3.11 or newer.
- Use FastAPI and Pydantic rather than ad hoc validation.
- Use explicit return types for service functions.
- Keep route functions short.
- Use `HTTPException(status_code=404, detail="Product not found")` for missing products.
- Use Pydantic `Field` constraints for domain data.
- Import application modules with the `app` package path.

### React and JavaScript

- Use React function components and hooks.
- Use controlled inputs for form state.
- Keep network construction in `frontend/src/api.js`.
- Use `encodeURIComponent` for search values.
- Preserve the `isMounted` guard for asynchronous catalogue updates.
- Use stable identifiers such as product `id` as React keys.
- Format prices for the Indian locale only when displaying a user-facing price.

## 5. API standards

- Prefix product routes with `/api/products`.
- Use `response_model=list[Product]` for catalogue collections.
- Use Pydantic response validation rather than returning unstructured dictionaries.
- Return `404` with the established detail text for absent product IDs.
- Treat threshold values as non-negative integers.
- Trim and case-fold search terms and match names by substring.
- Define explicit status codes for validation, missing resources, and upstream failures.
- Document public API changes in README or dedicated API documentation.

## 6. Testing standards

Backend tests use FastAPI `TestClient` and module-level test client setup.

Required checks:

- health endpoint;
- list and filtered catalogue behavior;
- missing resource behavior;
- low-stock boundary behavior;
- Pydantic validation constraints;
- exact public JSON values or stable identifiers;
- status codes and error details.

Commands:

```powershell
cd backend
python -m pytest
python -m pytest tests/test_products.py::test_search_products
```

Frontend changes require at least a production build because no frontend test runner exists:

```powershell
cd frontend
npm run build
```

Add browser verification for visible flows when browser tooling is available.

## 7. Security standards

- No credentials or `.env` secrets in source control.
- Keep CORS restricted to known frontend origins.
- Validate all query and path input.
- Do not expose internal exceptions or in-memory implementation details.
- Do not log credentials, tokens, or personal data.
- Review dependencies and GitHub Actions permissions.
- Treat future authentication, authorization, payment, order, and customer-data work as security-sensitive.
- Use least privilege for deployment and CI credentials.

## 8. Logging and observability

The current application has no structured logging configuration. New logging must:

- avoid sensitive values;
- use request and correlation identifiers when a request infrastructure is added;
- avoid logging the complete response body for normal operations;
- distinguish validation, not-found, and unexpected server failures;
- preserve human-readable startup and request failure details.

## 9. CI/CD

Pull requests and main pushes should run:

- backend dependency installation;
- backend pytest suite;
- frontend dependency installation;
- frontend production build;
- dependency and secret scanning when enabled;
- artifact generation and review.

Environments must inject configuration and secrets at runtime. CI must not print secret values.

## 10. Pull requests

Every pull request must include:

- issue or customer outcome;
- summary;
- architecture and contract impact;
- test evidence;
- security impact;
- UI evidence for visible changes;
- migration or rollback notes;
- documentation changes.

## 11. Onboarding

1. Install Python 3.11+ and Node.js/npm.
2. Install backend requirements in `backend/.venv`.
3. Start FastAPI on port `8000`.
4. Install frontend dependencies and start Vite on port `5173`.
5. Open Swagger at `/docs` and verify `/health`.
6. Run pytest and the frontend build.
7. Read the API, architecture, test, and security documents before changing contracts.

## 12. Definition of done

A change is complete when:

- acceptance criteria pass;
- existing behavior remains stable;
- relevant tests pass;
- frontend build passes for frontend changes;
- security and API impacts are reviewed;
- documentation is synchronized;
- no secrets or generated artifacts are committed;
- rollback or no-regression behavior is understood.
