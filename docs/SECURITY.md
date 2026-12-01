# Security Guardrails

## Data and secrets

- Never commit credentials, environment secrets, private keys, or customer data.
- Externalize runtime configuration.
- Do not log authorization headers or request credentials.
- Use approved secret storage for deployment credentials.

## API

- Keep CORS restricted to known frontend origins.
- Validate path and query input.
- Preserve Pydantic model constraints.
- Return stable public error details.
- Do not expose stack traces or internal object state.

## Future sensitive domains

Order processing, customer services, authentication, authorization, payments, and persistent inventory require threat modeling before implementation.

Review:

- authorization boundaries;
- input and output validation;
- audit requirements;
- privacy and retention;
- transactional integrity;
- dependency risk;
- least-privilege CI and deployment permissions.
