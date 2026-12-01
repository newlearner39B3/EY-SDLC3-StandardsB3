# Security Policy

## Reporting

Do not publish suspected vulnerabilities in public issues or pull request discussions. Report private findings through the repository owner's approved security channel and include reproducible steps, impact, and affected endpoints.

## Current security boundaries

- CORS is restricted to `http://localhost:5173` in development.
- Product prices and stock quantities use Pydantic validation.
- The API has no authentication or authorization in the current implementation.
- Product data is module-level and in-memory.
- There are no database credentials or external integrations in the current implementation.

## Guardrails

- Never commit `.env` files, API keys, passwords, tokens, or private certificates.
- Validate and constrain external input at the HTTP boundary.
- Do not return stack traces or internal object state in API errors.
- Do not log tokens, credentials, personal data, or complete request headers.
- Do not broaden CORS for convenience.
- Do not introduce authentication, authorization, payments, or customer data handling as a mock-only implementation; document the threat model and persistence boundaries.
- Review dependency changes and CI permissions before merging.
