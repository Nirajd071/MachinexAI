<div align="center">

<img src="artifacts/ipm-mfds-cockpit/public/machinexai-emblem.png" width="150" alt="MachinexAI Emblem" />

# ⚙️ MachinexAI · IPM-MFDS

### **Dual-Track Predictive Maintenance, 3D Digital Twins, XAI Root-Cause Diagnostics & Automated ISO 10816-3 Work Orders**

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](backend/requirements.txt)
[![FastAPI + WS](https://img.shields.io/badge/Gateway-FastAPI%20%2B%20WebSocket-009688?style=for-the-badge&logo=fastapi&logoColor=white)](backend/server.py)
[![React 19 + Three.js](https://img.shields.io/badge/Cockpit-React%2019%20%2B%20Three.js-0284C7?style=for-the-badge&logo=react&logoColor=white)](artifacts/ipm-mfds-cockpit/package.json)
[![Dual-Track ML](https://img.shields.io/badge/AI-IsolationForest%20%2B%20RF-7C3AED?style=for-the-badge&logo=scikitlearn&logoColor=white)](backend/ai_engine.py)
[![SQLite WAL + PDF](https://img.shields.io/badge/Ledger-SQLite%20WAL%20%2B%20ReportLab-0F766E?style=for-the-badge&logo=sqlite&logoColor=white)](backend/db.py)
[![Tests](https://img.shields.io/badge/Tests-12%20Py%20%2B%203%20JS-2563EB?style=for-the-badge)](backend/tests)

<p>
  <a href="#highlights">Highlights</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#api-endpoints">API &amp; Telemetry</a> •
  <a href="#config-tests">Config &amp; Tests</a> •
  <a href="#structure">Structure</a>
</p>

</div>

---

> [!IMPORTANT]
> **Dual-Mode Technician Cockpit (`IPM-MFDS`):** MachinexAI monitors a 4-asset fleet — **CNC Mill #1 (`CNC-01`)**, **CNC Mill #2 (`CNC-02`)**, **Ender-3 Pro (`PRN-01`)**, and live Linux host CPU/battery hardware (**Acer Nitro Host PC `PC-01`**). The React + Three.js cockpit defaults to a self-contained **20 Hz browser simulator (`VITE_USE_MOCK=true`)** and connects to the **FastAPI telemetry gateway (`:8000`)** when `VITE_USE_MOCK=false` (configured automatically via `start_all.sh` or `.env.local`) without silently falling back on gateway failure. ML baselines in `ai_engine.py` are trained on synthetic run-to-failure trajectories, so `failure_probability` and `RUL` are prototype risk heuristics rather than field-calibrated reliability guarantees.

---

<a id="highlights"></a>

## 📊 At a Glance

<table>
  <tr>
    <td align="center" width="25%">
      <h3>🧠 Dual-Track AI</h3>
      <sub><b>Isolation Forest + Random Forest</b><br/>Per-machine z-score baselines, 30-tick rolling slope buffer &amp; asymmetric EWMA health</sub>
    </td>
    <td align="center" width="25%">
      <h3>📡 ~15 Hz Live Stream</h3>
      <sub><b>FastAPI + WebSocket Fan-Out</b><br/>65 ms telemetry loop, 1,000-tick ring buffer, SQLite WAL batching &amp; &lt; 400 ms chaos loop</sub>
    </td>
    <td align="center" width="25%">
      <h3>🏭 3D Twin + XAI</h3>
      <sub><b>Three.js Fleet Visualization</b><br/>ISO 10816-3 Zone A–D grading, top-4 sensor risk weights &amp; fault-physics RUL</sub>
    </td>
    <td align="center" width="25%">
      <h3>📄 Closed-Loop Repair</h3>
      <sub><b>PDF Work Orders + SMTP/SMS</b><br/>ReportLab ISO-stamped tickets, Nodemailer alerts &amp; self-healing technician sign-off</sub>
    </td>
  </tr>
</table>

---

<a id="architecture"></a>

## 🧭 System Architecture

```mermaid
flowchart TD
    SIM["Physics Fleet Simulator (CNC-01, CNC-02, PRN-01)"] --> LOOP["FastAPI 65 ms Inference Loop"]
    HOST["HostHardwareSimulator (PC-01 via hwmon and psutil)"] --> LOOP

    LOOP --> AI["DualTrackAIEngine (IsolationForest, RandomForest, ISO 10816-3, XAI and RUL)"]
    AI --> RING["In-Memory Ring Buffer (1,000 Ticks per Machine)"]
    AI --> DB["SQLite WAL Ledger (ipm_mfds.db batched every 20 ticks)"]
    AI --> WS["WebSocket Fan-Out (/ws/telemetry/live)"]
    AI --> ALERT{"Critical Entered or Risk Jump?"}

    ALERT -- "60 s Cooldown Cleared" --> MAILER["notify_mailer.js (Nodemailer HTML Email and SMS Gateway)"]
    WS --> UI["React + Three.js Cockpit (:5173)"]
    RING --> REST["FastAPI REST Routes (/machines, /history, /model/metrics)"]
    DB --> REST
    REST --> UI

    UI -- "PATCH /chaos/inject (Forced Tick)" --> LOOP
    UI -- "GET /work-order/pdf" --> PDF["ReportLab ISO 10816-3 Work Order PDF"]
    PDF --> MAILER
    UI -- "POST /work-order/sign-off" --> SIGNOFF["Complete Work Order, Log Maintenance and Reset Fault"]
    SIGNOFF --> LOOP
```

<details>
<summary><b>🔬 Deep Dive: 5-Layer Telemetry, AI Scoring, Fleet Profiles &amp; Closed-Loop Actuation (Click to Expand)</b></summary>

1. **Layer 0 — Per-Machine Synthetic Model Training** ([backend/ai_engine.py](backend/ai_engine.py))
   - Trains independent models at FastAPI startup (`get_ai_engine()`) for each asset using `1,500` nominal samples (for `train_mean`, `train_std`, and `IsolationForest(n_estimators=100, contamination=0.03)`) plus `1,800` combined normal + severity-spectrum (`0.10–1.0`) samples split 75/25 (`sample_count = 450` held-out validation exposed at `/model/metrics`).
   - Fits a binary `RandomForestClassifier` (`failure_probability`) and a 5-class `RandomForestClassifier` diagnosing `Normal`, `Bearing Spall`, `Spindle Overheat`, `Belt Slip`, and `Gradual Mechanical Drift`.
   - Spindle machines (`CNC-01`, `CNC-02`, `PC-01`) use 9 channels (`temperature_c`, `temp_rate_c_per_min`, `vibration_rms_mm_s`, `vibration_crest_factor`, `motor_current_a`, `spindle_rpm`, `rpm_volatility`, `workload_pct`, `operating_hours`); `PRN-01` (`has_spindle = False`) omits `spindle_rpm` (8 channels).

2. **Layer 1 &amp; 3 — Digital Twin Simulator, Live Host Sensors &amp; Forced-Tick Circuit** ([backend/simulator.py](backend/simulator.py), [backend/server.py](backend/server.py))
   - `MachineSimulator` couples workload, RPM volatility, vibration RMS/crest factor, Newton-cooling thermal inertia, motor current, and operating hours. Fault levels ramp at `30` percentage points/second, ramping active faults down to zero before switching fault types.
   - `HostHardwareSimulator` (`PC-01`) reads Linux `/sys/class/hwmon/hwmon*` (`coretemp`, `k10temp`, `zenpower`, `cpu_thermal`) or `psutil.sensors_temperatures()`, `psutil.cpu_percent`, `/sys/class/power_supply/BAT1/current_now`, and context switches with EMA smoothing, plus a fault-perturbation overlay so all 4 telemetry charts can be demonstrated on `PC-01`.
   - `PATCH /chaos/inject` updates the target fault and immediately evaluates + broadcasts a forced tick over `/ws/telemetry/live` (`< 400 ms` loop latency tracked in the UI header).

3. **Layer 2 — Health Fusion, ISO 10816-3 Grading, XAI &amp; RUL** ([backend/ai_engine.py](backend/ai_engine.py))
   - **ISO 10816-3 vibration velocity zones:** Zone A (`<= 2.8 mm/s`, penalty `0`), Zone B (`> 2.8`, penalty `4`), Zone C (`> 4.5`, penalty `14`), Zone D (`> 7.0`, penalty `32`).
   - **Asymmetric EWMA health:** Rapidly reacts to degradation (`alpha = 0.35`) and recovers gradually (`alpha = 0.04`) across `NOMINAL`, `WARNING`, and `CRITICAL`.
   - **Explainable AI (XAI):** Blends `0.5 * fault_prior + 0.5 * rf.feature_importances_` weighted by `1 + min(6.0, |z|) * 0.5` and reports the top 4 normalized drivers.
   - **Prognostics (`RUL`):** Estimates remaining operating hours by fault class, scaled by `RollingFeatureBuffer(maxlen=30)` `degradation_trend`, and returns a `[0.78x, 1.25x]` range when non-nominal.

4. **Layer 4 &amp; 5 — Hybrid Storage, PDF Work Orders, SMTP/SMS Alerts &amp; Sign-Off** ([backend/db.py](backend/db.py), [backend/pdf_generator.py](backend/pdf_generator.py), [backend/notify_mailer.js](backend/notify_mailer.js))
   - **Hot + Cold Storage:** `ring_buffers` hold `1,000` ticks per machine in RAM while `ipm_mfds.db` (SQLite WAL mode) persists batches every 20 ticks (`~1 s`); `GET /history` merges and timestamp-deduplicates both stores.
   - **PDF Work Orders:** ReportLab builds letter-sized ISO 10816-3 tickets with equipment power/LOTO specs, XAI sensor evidence, machine-specific spare-part SKUs, and 5-step maintenance SOP checklists, logging `DISPATCHED` rows in `work_orders`.
   - **Automated Alerting:** Triggers with a 60 s per-machine cooldown when status enters `CRITICAL` or `failure_probability` reaches `>= 0.35` / jumps `>= 0.15`, spawning `notify_mailer.js` with inline HTML, plain-text, optional SMS carrier gateway mail, and base64 PDF attachment.
   - **Closed-Loop Recovery:** `POST /work-order/sign-off` marks the latest dispatched work order `COMPLETED`, records a row in `maintenance_records`, clears simulator faults (`None, 0.0`), and pushes a live recovery tick.

**Monitored Fleet Profiles**

| Machine ID | Display Name | Type / Role | Nominal Speed | Nominal Current | Initial Hours |
|---|---|---|---:|---:|---:|
| `CNC-01` | **CNC Mill #1** *(Haas VF-2)* | 3-Axis Spindle Lathe | `4,950 RPM` | `5.20 A` | `1,248.5 hrs` |
| `CNC-02` | **CNC Mill #2** *(DMG MORI CMX 1100V)* | Heavy Production Mill | `3,400 RPM` | `5.20 A` | `2,816.2 hrs` |
| `PRN-01` | **Ender-3 Pro** | FDM 3D Printer (`has_spindle=False`) | Direct Feed (`0 RPM`) | `2.40 A` | `684.7 hrs` |
| `PC-01` | **Acer Nitro Host PC** | Live Linux Hardware Rig (`hwmon` + `psutil`) | `3,100 RPM` *(sim fan)* | `4.50 A` *(+ BAT1)* | Host Uptime |

</details>

---

<a id="quick-start"></a>

## ⚡ Quick Start

### 1. Prerequisites &amp; Dependency Installation

- **Python 3.10+** for the FastAPI gateway, ML engine, SQLite ledger, and ReportLab PDFs
- **Node.js 20+ &amp; `pnpm`** (`package.json` enforces `pnpm` in its `preinstall` hook; `npm`/`yarn` are rejected)
- **`curl`** if launching via `./start_all.sh`

```bash
git clone https://github.com/Nirajd071/MachinexAI.git
cd MachinexAI

# 1. Install FastAPI gateway & ML dependencies
python3 -m pip install -r backend/requirements.txt

# 2. Install frontend pnpm workspace dependencies
pnpm install --frozen-lockfile

# 3. Optional: Install Nodemailer dependency for SMTP/SMS alerting
pnpm --dir backend install --frozen-lockfile
```

### 2. Launch Full Stack (`start_all.sh`)

```bash
./start_all.sh
```

- **Technician Cockpit:** `http://localhost:5173`
- **FastAPI Health Probe:** `http://localhost:8000/health`
- **Logs:** `backend/backend.log` and `frontend.log`

### 3. Manual Mode &amp; Live Gateway Connection

```bash
# Terminal 1 — FastAPI telemetry & AI gateway (:8000)
cd backend
python3 -m uvicorn server:app --host 0.0.0.0 --port 8000

# Terminal 2 — React + Three.js cockpit (:5173, defaults to local 20 Hz mock simulator)
pnpm --filter @workspace/ipm-mfds-cockpit run dev
```

To switch the cockpit from the default browser mock engine (`VITE_USE_MOCK=true`) to the live FastAPI gateway (`:8000`), copy [artifacts/ipm-mfds-cockpit/.env.example](artifacts/ipm-mfds-cockpit/.env.example) to `artifacts/ipm-mfds-cockpit/.env.local` and set:

```dotenv
VITE_USE_MOCK=false
VITE_API_URL=http://localhost:8000
VITE_WS_URL=ws://localhost:8000/ws/telemetry/live
```

> [!TIP]
> **Physical Host Thermal Demo (`PC-01`):** Run `python3 backend/stress_pc.py` only when intentionally demonstrating live hardware stress. It spawns multi-core numerical workers in 3 stages (`3 cores -> 7 cores -> all cores`) so `PC-01` visibly climbs through `NOMINAL -> WARNING -> CRITICAL` (using `86°C / 91°C` on AC power or `50°C / 55°C` on battery). You can also open [artifacts/ipm-mfds-cockpit/standalone.html](artifacts/ipm-mfds-cockpit/standalone.html) for the standalone Three.js twin preview.

---

<a id="api-endpoints"></a>

## 🔌 API Endpoints, Fault Injection &amp; Cockpit Panels

### FastAPI REST &amp; WebSocket Interface (`:8000`)

| Method &amp; Path | Purpose | Key Parameters / Contract |
|---|---|---|
| `GET /health` | Service readiness probe | Returns `{ "status": "ok", "service": "machinexai-backend", "time": ... }` |
| `GET /machines` | List monitored fleet assets | Reads `machines` table (`machine_id`, `name`, `type`, `operating_hours`, `service_age_hrs`) |
| `GET /model/metrics` | Per-machine synthetic validation scores | Exposes `failure_risk` (`accuracy`, `precision`, `recall`, `brier_score`) and `fault_diagnosis` (`sample_count: 450`) |
| `GET /history` | Hydrate cockpit chart history | `?machine_id={id}&limit=1000` (merges &amp; deduplicates SQLite + `ring_buffers`) |
| `GET /maintenance` | Historical repair ledger | `?machine_id={id}` sorted newest first |
| `PATCH /chaos/inject` | Forced-tick fault injection | JSON `{ machine_id, fault_type, intensity }` (`0..100`) -> immediate AI tick + WS broadcast |
| `GET /work-order/pdf` | Download ISO 10816-3 work order | `?machine_id={id}` returns `application/pdf` &amp; logs `DISPATCHED` row in `work_orders` |
| `GET /work-orders` | List dispatched/completed work orders | Optional `?machine_id={id}` filter |
| `POST /work-order/sign-off` | Closed-loop technician sign-off | JSON `{ machine_id, technician, notes?, part_replaced? }` -> completes WO, logs repair &amp; clears fault |
| `POST /notify/critical` | Manual emergency email/SMS dispatch | `?machine_id={id}` invokes `backend/notify_mailer.js` with attached PDF |
| `POST /alert/admin` | Admin alert endpoint used by UI | JSON `{ "machine_id": "..." }` alias for `dispatch_emergency_alert` |
| `WS /ws/telemetry/live` | Real-time telemetry &amp; AI stream | Broadcasts per-machine JSON frames at `~15–20 FPS` (`65 ms` backend tick interval) |

<details>
<summary><b>⚡ View Supported Fault Modes, Cockpit Modules &amp; Workspace Scaffolding</b></summary>

**Validated `ChaosRequest.fault_type` Values (`PATCH /chaos/inject`)**

| Fault ID | Physical / Overlay Signature | Cockpits (`CNC` / `PRN-01` / `PC-01`) |
|---|---|---|
| `bearing_spall` | Elevated vibration RMS + crest factor surge | Bearing Spall / Gantry Resonance / Fan Imbalance |
| `spindle_overheat` | Steep `dT/dt` thermal runaway &amp; high temperature | Spindle Overheat / Thermal Runaway / Thermal Throttle |
| `current_overload` | Motor / PSU / VRM drive current surge | Overcurrent Trip / 24V Stepper Surge / VRM Power Surge |
| `belt_slip` | Speed drop (`spindle_rpm`) &amp; `rpm_volatility` spike | Belt Slip / Extruder Clog / Fan Motor Stall |
| `gradual_drift` | Progressive multi-channel wear drift | Gradual Mechanical Drift |
| `cascading_failure` | Combined multi-channel failure across all 4 plots | Trigger All 4 Graphs (`Cascading Multi-System Failure`) |

**Cockpit Modules (`artifacts/ipm-mfds-cockpit/src/`)**
- `ThreeDigitalTwin.tsx` — Interactive Three.js 3D models (`cnc`, `prn`, `pc`) with orbit drag/zoom, optional auto-rotate, and health-state lighting (`#2E9E4F`, `#E0A100`, `#D32F2F`).
- `ChaosPanel.tsx` — Machine-adaptive fault preset triggers, `0–100%` intensity slider, and `Self-Heal / Clear All Faults` reset.
- `HealthGauge.tsx`, `AiScores.tsx`, `RulCard.tsx` — Live EWMA health score, ISO 10816-3 zone, Isolation Forest + failure probability sparklines, and RUL horizon.
- `TelemetryCharts.tsx` &amp; `XaiPanel.tsx` — 4 synchronized 60-second waveform plots (`Vibration`, `Temperature`, `Current`, `RPM`) plus normalized top-4 XAI driver bars.
- `MaintenanceTable.tsx` &amp; `ActionPanel.tsx` — Repair history ledger, PDF work-order download (`createMockWorkOrder` fallback exists in `api.ts`, while `ActionPanel.tsx` calls `API_URL`), admin alert button, and digital sign-off modal.

> [!NOTE]
> `artifacts/api-server`, `lib/api-spec`, `lib/api-zod`, `lib/api-client-react`, and `lib/db` belong to a separate Express/Drizzle API scaffold (`/api/healthz`) in the pnpm workspace and are not the Python FastAPI telemetry gateway used by `ipm-mfds-cockpit`.

</details>

---

<a id="config-tests"></a>

## ⚙️ Configuration &amp; Verification

### Running Automated Tests &amp; Type Checks

```bash
# 1. Backend Python unit suite (12 tests: AI validation, fault ramping, PC-01, routes, CORS, PDF & sign-off)
python3 -m unittest discover -s backend/tests -v

# 2. Backend Node mailer contract suite (3 tests: SMTP guard, email+SMS dispatch & gateway error reporting)
pnpm --dir backend test

# 3. Frontend cockpit TypeScript check
pnpm --filter @workspace/ipm-mfds-cockpit run typecheck

# 4. Full workspace typecheck & build
pnpm run build
```

<details>
<summary><b>🎛️ View All Environment Variables (`backend/.env.example` &amp; `artifacts/ipm-mfds-cockpit/.env.example`)</b></summary>

**Backend Gateway ([backend/.env.example](backend/.env.example))**

| Variable | Default | Purpose |
|---|---|---|
| `SMTP_HOST` | `""` | SMTP server hostname (required with `SMTP_USER` &amp; `SMTP_PASS` to enable live alerts) |
| `SMTP_PORT` | `587` | SMTP server port |
| `SMTP_USER` | `""` | SMTP username / sender address |
| `SMTP_PASS` | `""` | SMTP password or app password |
| `SMTP_SECURE` | `false` | Set `true` for TLS (`465`) |
| `ADMIN_EMAIL` | `technician@example.com` | Primary recipient for HTML emergency alerts + PDF attachment |
| `ADMIN_PHONE_EMAIL` | `""` | Optional carrier email-to-SMS gateway address |
| `SMTP_TEST_MODE` | `false` | Set `true` (requires internet) to use Nodemailer Ethereal preview URLs without SMTP credentials |
| `CORS_ORIGINS` | `http://localhost:5173,http://127.0.0.1:5173` | Comma-separated allowed browser origins |

**Frontend Cockpit ([artifacts/ipm-mfds-cockpit/.env.example](artifacts/ipm-mfds-cockpit/.env.example) &amp; [vite.config.ts](artifacts/ipm-mfds-cockpit/vite.config.ts))**

| Variable | Default | Purpose |
|---|---|---|
| `VITE_USE_MOCK` | `true` | `true` = browser 20 Hz simulator; `false` = live FastAPI + WebSocket mode |
| `VITE_API_URL` | `http://localhost:8000` | FastAPI HTTP base URL |
| `VITE_WS_URL` | `ws://localhost:8000/ws/telemetry/live` | FastAPI WebSocket telemetry stream URL |
| `PORT` | `5173` | Vite dev/preview port (`vite.config.ts`) |
| `BASE_PATH` | `/` | Vite public base path (`vite.config.ts`) |

</details>

---

<a id="structure"></a>

## 📁 Project Structure

<details>
<summary><b>🗂️ Expand Repository File Tree (`MachinexAI/`)</b></summary>

```text
MachinexAI/
├── start_all.sh                                  # Launches FastAPI (:8000) & Vite cockpit (:5173)
├── package.json                                  # Root pnpm workspace scripts (build, typecheck)
├── pnpm-workspace.yaml                           # pnpm catalog, platform overrides & package globs
├── README.md                                     # Project documentation
├── replit.md                                     # Workspace operations notes
├── backend/
│   ├── .env.example                              # SMTP, recipient & CORS environment template
│   ├── README.md                                 # Backend architecture & API reference
│   ├── requirements.txt                          # Python dependencies (FastAPI, scikit-learn, ReportLab, psutil)
│   ├── package.json                              # Node dependency manifest (nodemailer) & test script
│   ├── server.py                                 # FastAPI REST/WebSocket server, forced-tick & auto-alert loop
│   ├── ai_engine.py                              # Layer 0 training, IsolationForest/RF scoring, ISO 10816-3, XAI & RUL
│   ├── simulator.py                              # Coupled physics FleetSimulator & Linux hwmon HostHardwareSimulator
│   ├── db.py                                     # SQLite WAL persistence (machines, telemetry, work orders, maintenance)
│   ├── pdf_generator.py                          # ReportLab ISO 10816-3 work order PDF builder with spare-part SKUs & SOPs
│   ├── notify_mailer.js                          # Nodemailer HTML email & carrier-SMS alert dispatcher
│   ├── stress_pc.py                              # 3-stage CPU load generator for PC-01 thermal demo
│   └── tests/
│       ├── test_ps8_requirements.py              # 12 unittest checks for AI, physics, routes, CORS, PDF & sign-off
│       └── test_mailer_contract.js               # 3 node:test checks for SMTP guard & SMS error reporting
├── artifacts/
│   ├── ipm-mfds-cockpit/                         # Primary React 19 + Vite + TypeScript + Three.js cockpit
│   │   ├── .env.example                          # Mock/live mode & FastAPI URL template
│   │   ├── package.json                          # Frontend dependencies & scripts (dev, build, serve, typecheck)
│   │   ├── vite.config.ts                        # Vite port, alias & Replit plugin configuration
│   │   ├── standalone.html                       # Standalone Three.js 3D digital twin preview
│   │   ├── public/
│   │   │   └── machinexai-emblem.png             # Project emblem used in cockpit & docs
│   │   └── src/
│   │       ├── App.tsx                           # Cockpit layout, alert audio, toast & state orchestration
│   │       ├── api.ts                            # FastAPI HTTP client & mock PDF builder
│   │       ├── mockEngine.ts                     # 20 Hz client-side fault & telemetry simulator
│   │       ├── types.ts                          # TypeScript contracts & default fleet seeds
│   │       ├── hooks/
│   │       │   ├── useCockpit.ts                 # Machine selection, 60 s chart buffer, chaos debounce & sign-off
│   │       │   └── useTelemetrySocket.ts         # WebSocket lifecycle, reconnect backoff, FPS & stale detection
│   │       └── components/                       # Header, FleetBar, ChaosPanel, HealthGauge, AiScores, RulCard,
│   │                                             # ThreeDigitalTwin, TelemetryCharts, XaiPanel, MaintenanceTable, ActionPanel
│   ├── api-server/                               # Separate Express /healthz workspace scaffold
│   └── mockup-sandbox/                           # Component preview sandbox artifact
├── lib/                                          # Shared workspace packages (api-spec, api-zod, api-client-react, db)
└── scripts/                                      # Workspace utility & post-merge scripts
```

</details>
