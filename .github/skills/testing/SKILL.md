---
name: testing
description: Identify and run the relevant backend tests and frontend build for a change, then report evidence and uncovered checks.
---

# Testing

1. Identify the public behavior affected.
2. Select the narrowest relevant pytest node.
3. Run `python -m pytest tests/test_products.py::test_name` from `backend/`.
4. Run `python -m pytest` for the full backend suite.
5. Run `npm run build` from `frontend/` for frontend or contract changes.
6. Verify browser-visible flows when available.
7. Report passes, failures, and unavailable checks.
