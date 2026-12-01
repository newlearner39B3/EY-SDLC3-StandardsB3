---
name: backend-feature
description: Implement or review a backend feature for the FastAPI product catalogue. Use for routes, Pydantic models, product services, in-memory state, and HTTP tests.
---

# Backend Feature

1. Identify the route, service, model, and test impact.
2. Keep route functions thin.
3. Keep filtering and lookup logic in `product_service.py`.
4. Preserve Pydantic constraints and public response shapes.
5. Return the established not-found detail for absent products.
6. Add or update public `TestClient` cases.
7. Run focused tests and then `python -m pytest`.
