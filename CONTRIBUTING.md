# Contributing

## SDLC workflow

1. Create or link an issue describing the customer or store-operation outcome.
2. Define acceptance criteria and identify affected backend, frontend, API, and test surfaces.
3. Use the architecture agent for cross-layer or contract changes.
4. Implement the smallest complete change.
5. Run focused tests and builds.
6. Complete security and release-readiness review.
7. Open a pull request using the repository template.

## Local setup

Backend:

```powershell
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload
```

Frontend:

```powershell
cd frontend
npm install
npm run dev
```

## Validation

```powershell
cd backend
python -m pytest
python -m pytest tests/test_products.py::test_search_products
```

```powershell
cd frontend
npm run build
```

Frontend test and lint tooling is not currently configured.

## Pull requests

Include:

- linked issue and customer impact;
- summary of architecture and contract changes;
- test commands and results;
- security considerations;
- screenshots or browser verification for visible UI changes;
- migration or rollback notes if deployment behavior changes.
