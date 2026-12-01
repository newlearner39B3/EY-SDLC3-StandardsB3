# EY SDLC Level 3 Standards

Reusable GitHub Copilot assets for the Reliance Digital Store Operations project. This repository defines an evidence-based SDLC framework for requirements, architecture, implementation, testing, security, release, operations, and maintenance across the existing FastAPI and React application.

## Framework

- [`docs/SDLC-STANDARDS.md`](docs/SDLC-STANDARDS.md): canonical lifecycle and quality rules.
- [`.github/copilot-instructions.md`](.github/copilot-instructions.md): repository-wide Copilot instructions.
- [`.github/agents/`](.github/agents): specialized agents for architecture, backend, frontend, testing, security, and release.
- [`.github/skills/`](.github/skills): reusable implementation and review workflows.
- [`.github/workflows/`](.github/workflows): CI quality gates.
- [`CONTRIBUTING.md`](CONTRIBUTING.md): contributor workflow.
- [`SECURITY.md`](SECURITY.md): security reporting and guardrails.

## Supported application architecture

- Backend: Python 3.11+, FastAPI, Pydantic, pytest.
- Frontend: React 18, Vite, JavaScript.
- HTTP API: `/api/products`, `/api/products/{id}`, `/api/products/low-stock`, and `/health`.
- Backend source of truth: `_PRODUCTS` in `backend/app/services/product_service.py`.
- Frontend API boundary: `frontend/src/api.js`.
- Development hosts: backend `http://127.0.0.1:8000`; frontend `http://localhost:5173`.

## Adoption

Copy the relevant `.github/agents`, `.github/skills`, `.github/copilot-instructions.md`, workflow, and documentation files into the Reliance Digital application repository. Tailor only environment-specific values; preserve the architecture boundaries and SDLC gates.

