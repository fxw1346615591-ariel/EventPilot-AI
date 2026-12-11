# Local setup

Use Python 3.12 and Node.js 20, matching the original CI configuration. From the repository root:

## Backend

```bash
python -m venv .venv
```

Activate on macOS/Linux: `source .venv/bin/activate`. On Windows PowerShell: `.\.venv\Scripts\Activate.ps1`.

```bash
python -m pip install -r backend/requirements.txt
python -m uvicorn src.api.app:app --app-dir backend --port 8000
```

Mock mode is the default. Check `http://localhost:8000/api/health` or API docs at `http://localhost:8000/docs`.

## Frontend

Open a second terminal at the repository root:

```bash
cd frontend
npm ci
npm run dev
```

Customer: `http://localhost:5173/`; supplier: `http://localhost:5173/?view=vendor`.

## Optional live LLM

Set `PLANNER_LLM_MODE=live`, `OPENAI_API_KEY` and `OPENAI_MODEL` in the backend process environment before starting Uvicorn. See `.env.example` for supported settings. Do not commit credentials or expose them in frontend code. Live calls may incur charges.

## Checks

From the root: `python -m pytest backend/tests -q`. From `frontend/`: `npm run build`.

The portfolio preparation attempted backend tests but collection failed because `openai` was not installed. Offline `npm ci` failed due to missing cached packages. Install dependencies and rerun checks before claiming the system is verified. See the original [project guide](original-project-guide.md) for additional API and demo details.

## Deployment boundary

Use a local demonstration or screen recording. Public deployment requires additional authentication, authorization, security review, persistent session design and disabling or protecting demo reset controls. No production deployment is included.
