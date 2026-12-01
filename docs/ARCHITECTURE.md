# Architecture

## Runtime boundaries

The Reliance Digital application is a two-process catalogue service:

```text
Browser
  -> React 18 application
  -> Vite development server
  -> HTTP fetch
  -> FastAPI application
  -> Product service
  -> In-memory Pydantic product collection
```

## Backend

- `app/main.py`: FastAPI instance, CORS, route definitions, query constraints, and HTTP exceptions.
- `app/models.py`: Pydantic `Product` contract.
- `app/services/product_service.py`: `_PRODUCTS`, list, search, lookup, and low-stock operations.
- `tests/test_products.py`: HTTP-level pytest coverage.

## Frontend

- `src/main.jsx`: mounts React strict mode.
- `src/App.jsx`: search state, loading state, errors, and catalogue rendering.
- `src/api.js`: API base URL, URL encoding, fetch, and HTTP error handling.

## Rules

- Do not let route handlers implement catalogue filtering.
- Do not construct API URLs outside `api.js`.
- Do not read or mutate `_PRODUCTS` outside the product service.
- Do not change Pydantic constraints without updating API documentation and tests.
- Restart the backend to reset in-memory data.
- Introduce persistence only through a documented architecture decision and service boundary.
