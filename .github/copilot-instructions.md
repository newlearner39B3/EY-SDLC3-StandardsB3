# Reliance Digital Copilot Instructions

## Repository context

Reliance Digital Store Operations is a catalogue and inventory application supporting product browsing and store operations. The application is intentionally small: a Python/FastAPI backend and a React/Vite frontend communicate over HTTP.

## Architecture

- `backend/app/main.py`: FastAPI application, CORS, thin routes, HTTP exceptions, and response models.
- `backend/app/models.py`: Pydantic API contracts and validation.
- `backend/app/services/product_service.py`: in-memory product collection and business operations.
- `backend/tests/test_products.py`: public HTTP API tests with `TestClient`.
- `frontend/src/main.jsx`: React entry point and strict mode mounting.
- `frontend/src/App.jsx`: search, loading, error, and catalogue UI state.
- `frontend/src/api.js`: all frontend API URL and response handling.

Backend-to-service flow: route -> service function -> Pydantic model -> JSON response.
Frontend flow: `App.jsx` -> `fetchProducts` -> `/api/products` -> React state.

## Commands

```powershell
cd backend
python -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload
python -m pytest
python -m pytest tests/test_products.py::test_search_products
```

```powershell
cd frontend
npm install
npm run dev
npm run build
npm run preview
```

There is no frontend test or lint script in the current package manifest.

## Conventions

- `/api/products` is the product collection prefix.
- Search is trimmed and case-insensitive by substring.
- Low-stock threshold is a non-negative integer defaulting to `5`.
- Missing product IDs return `404` with `{"detail":"Product not found"}`.
- The in-memory collection is reset on backend restart.
- CORS allows `http://localhost:5173`.
- API prices use INR; stock uses `stock_quantity`.
- Keep route definitions thin and business logic in services.
- Keep API endpoint construction in `frontend/src/api.js`.
- Preserve React's `isMounted` async guard.
- Update API, frontend, tests, and documentation together when behavior changes.

## Change standards

- Use public HTTP behavior and status codes for backend tests.
- Add tests beside `backend/tests/test_products.py`.
- Test exact JSON values or stable identifiers rather than implementation-only details.
- Do not add a database, authentication system, or external service without an architecture decision.
- Do not broaden CORS or expose secrets for local convenience.
- Do not commit `.venv`, `node_modules`, caches, generated output, credentials, or environment secrets.
- Run the smallest relevant test first, then the full suite and frontend build.
