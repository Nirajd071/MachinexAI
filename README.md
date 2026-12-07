# MachinexAI — Predictive Maintenance Technician Cockpit

Predictive maintenance dashboard for CNC machines and 3D printers, built with a **React / Vite / TypeScript** frontend cockpit and a **FastAPI** live telemetry gateway.

## Architecture

- **`artifacts/ipm-mfds-cockpit`** — React + Vite + TypeScript technician cockpit with local simulator mode.
- **`backend/`** — FastAPI telemetry gateway, equipment simulator, AI predictive-maintenance engine, SQLite persistence, PDF report generation, and optional SMTP alerting.
- **`start_all.sh`** — Convenience launcher for starting both the FastAPI gateway (`:8000`) and Vite cockpit (`:5173`).

## Quick Start

### 1. Start both services
```bash
./start_all.sh
```
- **Dashboard:** `http://localhost:5173`
- **Backend Health:** `http://localhost:8000/health`

### 2. Run manually

**Frontend (local simulator mode):**
```bash
pnpm --filter @workspace/ipm-mfds-cockpit run dev
```

**Backend (FastAPI telemetry gateway):**
```bash
python3 -m pip install -r backend/requirements.txt
cd backend
python3 -m uvicorn server:app --host 0.0.0.0 --port 8000
```

To connect the cockpit to the live FastAPI gateway instead of mock mode, set `VITE_USE_MOCK=false` along with `VITE_API_URL` and `VITE_WS_URL`.

## Type Checking
```bash
pnpm --filter @workspace/ipm-mfds-cockpit run typecheck
```
