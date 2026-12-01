---
name: security-review
description: Apply repository security guardrails to code, configuration, dependencies, API changes, logging, and CI/CD.
---

# Security Review

1. Search for secrets and credential-bearing configuration.
2. Review CORS, input validation, HTTP errors, and logging.
3. Review dependency and GitHub Actions changes.
4. Identify authorization and privacy impact for new domains.
5. Verify the final diff contains no secrets or generated sensitive artifacts.
6. Report findings with exact files and remediation.
