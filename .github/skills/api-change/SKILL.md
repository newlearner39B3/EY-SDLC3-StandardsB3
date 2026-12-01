---
name: api-change
description: Analyze and implement FastAPI contract changes. Use for routes, query parameters, status codes, response models, and compatibility decisions.
---

# API Change

1. State the old and new contract.
2. Identify affected frontend calls and public tests.
3. Apply request constraints in FastAPI or Pydantic.
4. Keep service logic outside route handlers.
5. Define status codes and stable error payloads.
6. Update documentation and all affected tests.
7. Report compatibility, migration, and rollback implications.
