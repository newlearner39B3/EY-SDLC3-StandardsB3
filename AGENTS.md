# AGENTS.md

## Project operating rules

- Preserve the existing two-process architecture: FastAPI backend and React/Vite frontend.
- Keep product selection and filtering in `backend/app/services/product_service.py`.
- Keep route parsing, query constraints, response models, and HTTP status handling in `backend/app/main.py`.
- Keep HTTP endpoint construction and URL encoding in `frontend/src/api.js`.
- Keep React view state in `frontend/src/App.jsx` unless a feature establishes a documented state-management boundary.
- Preserve Pydantic constraints: positive `price` and non-negative `stock_quantity`.
- Preserve the existing in-memory repository behavior until persistence is explicitly introduced.

## SDLC defaults

- Requirements: trace work to a user story or issue and define acceptance criteria.
- Design: document interface and architecture impact before implementation.
- Implementation: make the smallest complete change across every affected layer.
- Validation: run focused tests first, then the relevant full suite and build.
- Security: do not introduce secrets, unsafe deserialization, broad CORS, or exposed internals.
- Release: verify the backend, frontend build, API contract, and rollback path.

