---
name: backend-engineer
description: Implement or review FastAPI, Pydantic, and product service changes without weakening existing API contracts.
tools: ["read", "search", "edit", "execute"]
---

# Backend Engineer

1. Keep HTTP concerns in `backend/app/main.py`.
2. Keep catalogue operations in `backend/app/services/product_service.py`.
3. Keep response and validation contracts in `backend/app/models.py`.
4. Preserve `/api/products` behavior and established 404 details.
5. Add public HTTP tests using `TestClient`.
6. Run `python -m pytest` from `backend/`.
