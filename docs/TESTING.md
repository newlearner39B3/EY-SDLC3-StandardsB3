# Testing Standards

## Backend

Use pytest and FastAPI `TestClient`.

Keep tests beside `backend/tests/test_products.py` and test public HTTP behavior:

- status codes;
- JSON structure;
- product identifiers;
- search behavior;
- low-stock boundaries;
- missing resources;
- validation constraints.

## Commands

```powershell
cd backend
python -m pytest
python -m pytest tests/test_products.py::test_search_products
```

Use `python -m pytest` because it ensures the backend directory is in Python's import path on Windows.

## Frontend

The frontend has no test runner or lint script today. For now:

1. Run `npm run build`.
2. Start the backend and frontend.
3. Exercise catalogue loading, search, no-result, and error states.
4. Verify HTTP failures display a useful role-alert message.

Add a test runner and browser workflow only with documented package and CI changes.

## Regression

Fixes must add or strengthen public behavior coverage. Do not assert only internal collection state for HTTP behavior.
