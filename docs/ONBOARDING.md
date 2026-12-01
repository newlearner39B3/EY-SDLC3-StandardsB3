# Developer Onboarding

## Prerequisites

- Python 3.11+
- Node.js and npm
- Git
- Windows PowerShell or an equivalent supported shell

## Start the backend

```powershell
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload
```

Verify `http://127.0.0.1:8000/health` and `http://127.0.0.1:8000/docs`.

## Start the frontend

```powershell
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

## Verify

```powershell
cd backend
python -m pytest

cd ../frontend
npm run build
```
