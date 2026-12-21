# SkyCrew Platform

**Autonomous Drone-in-a-Box Operations built for real human operators and fleet managers.**

When a perimeter sensor trips at 2:14 AM at a petrochemical terminal, your shift operator shouldn't be typing sentences into a chatbot or staring at GPU memory graphs. They need eyes on the fence in seconds, automatic airspace deconfliction around cranes and aircraft, a safe alternate landing pad if a dock lid jams mid-flight, and an incident brief pushed straight to Security—with every decision signed onto a regulator-ready audit chain.

**SkyCrew Platform** puts AI agents to work *behind* calm, zero-jargon human controls—for both the **24/7 Shift Operator** and the **Chief Pilot / Fleet Admin**.

> **Repository role:** This repository is the **README-only product & architecture hub** for the SkyCrew Platform. All source code, automated test suites, Docker stacks, Terraform configs, and CI pipelines live in the four focused repositories below.

---

## Built for Both Humans in the Loop

### 1. Calm, Zero-Friction Live Operations (`Shift Operator`)
- **Multi-Dock Fleet Health (`3/3 Ready`):** Monitor Dock 1, Dock 2, and Dock 3 at a glance (lid state, battery, wind, RTK, comms heartbeat). Unhealthy docks deterministically block unsafe launches before arming.
- **Zero-Friction Dispatch:** Click anywhere on the real Esri satellite map to send a drone directly to that point, launch one-click approved patrols, or let site alarm rules auto-dispatch—with an optional collapsible AI Assistant for ad-hoc requests and SOP questions.
- **Aviation-Grade Emergency Controls:** Unmistakable **`HOVER`**, **`RTH`**, and **`DIVERT`** controls always accessible at the top-right.
- **Actionable Incident Triage & Change Detection:** Plain-English severity (`CLEAR` / `ADVISORY` / `CRITICAL`), patrol-over-patrol occupancy delta (*"What changed since last patrol?"*), one-click `Confirm Incident` / `False Alarm` / `Send Alert` (Slack, MS Teams, ServiceNow, VMS webhook), and a print-ready **Flight & Incident Report (PDF)**.

![SkyCrew Live Operations Satellite Map](assets/map_satellite_overview.png)

### 2. Automatic Mid-Flight Diversion to Alternate Landing Pad (RALP)
What happens if the home dock lid jams while the drone is already airborne? Returning to a jammed dock is catastrophic. SkyCrew continuously monitors dock state and automatically computes a wind-aware, NFZ-safe route to the surveyed **`Alt Pad (RALP)`**, tagging training exercises clearly as `[DRILL]` so operators never confuse drills with real emergencies.

![Automatic Mid-Flight RALP Diversion on Dock Lid Jam](assets/map_divert_ralp.png)

### 3. Strategic & Tactical 4D Airspace Deconfliction
Close-up of the heading-aligned moving safety envelope (`dynamic-envelope`), 10 m / 20 m clearance rings, live intruder track (`Harbor UAV · 1.9 s to conflict`), predicted Closest Point of Approach (`✕`), and NFZ-checked avoidance detour & rejoin leg. Manned/ADS-B traffic uses velocity-scaled strategic lookahead (60 s well-clear buffers, smooth altitude step-down, or RALP diversion).

![40 m 4D Detect-and-Avoid Safety Envelope](assets/map_daa_zoom.png)

### 4. Fleet Admin & AI Agent Control Center (`Chief Pilot` / `Fleet Admin`)
Even the admin is a human—not a DevOps debugger. In **`Fleet Admin`** mode (with role-based access for `Shift Operator`, `Chief Pilot`, and `Fleet Admin`), fleet managers put AI agents to work in plain English:
- Toggle **AI Autonomy Guardrails** (*Auto-launch approved patrols*, *Auto-dispatch on site alarms*, *Auto-divert to Alt Pad if dock lid jams*, *Require Chief Pilot sign-off on high-risk flights*, *Auto-pause & retry on high wind*).
- Manage **Recurring Patrol Schedules & Alarm-to-Air Rules** (*Perimeter Patrol every 2h*, *Flare Stack every 6h*, *Fence Zone 4 Alarm → Auto-Dispatch Dock 1*).
- Run isolated **`Safety Drills`**, configure **Security/VMS Webhooks** & engineering exports (`QGC .plan`, `MAVLink`, `GeoJSON`, `ROS 2`), and inspect the **Regulator-Ready Verified Audit Chain**.

![Fleet Admin and AI Agent Control Center](assets/map_admin_agents.png)

### 5. Live Headless PX4 SITL Flight on AWS ECS Fargate
Replay of a real end-to-end autonomous flight (`85.28 m`) executed against headless PX4 SITL on AWS (`ap-south-1`).

![SkyCrew live AWS PX4 mission demo](https://raw.githubusercontent.com/aryanhood/skycrew/main/docs/demo.gif)

---

## How the Platform Works End-to-End

```mermaid
flowchart LR
  Trig["Human / Alarm Trigger (Map Click · Patrol · Schedule · Fence Alarm)"] --> Dock["Multi-Dock Health Gate (Dock 1..3 GO / CAUTION / NO-GO)"]
  Dock -->|"NO_GO (Lid Jam / Thermal / Link)"| Block["Deterministic Block (Never Arms)"]
  Dock -->|"GO / CAUTION"| Plan["AI Mission Planner + Local FTS5 / Pinecone SOPs"]
  Plan --> Safe["Deterministic Python Safety Rules (Geofence, Temp NFZs, Ceiling, Wind, Battery)"]
  Safe -->|"BLOCKED"| Block
  Safe -->|"HIGH Risk"| Hitl["Chief Pilot Sign-Off (RBAC + Durable SQLite 5-min Timeout)"]
  Hitl -->|"Reject / Timeout"| Block
  Hitl -->|"Approved"| Exec["Flight Executor (SimFlightClient / PX4 SITL MAVSDK)"]
  Safe -->|"LOW Risk"| Exec
  Exec <-->|"Strategic ADS-B + Tactical 4D DAA & RALP"| Daa["drone-agent (dynamic-envelope)"]
  Exec -->|"Lid Jam / DIVERT / HOVER / RTH"| Ralp["Safe Hold, RTH, or Auto-Divert to Alt Pad (RALP)"]
  Exec -->|"Inspection Frame"| Vlm["aerial-vlm (POST /v1/triage & /v1/analyze)"]
  Vlm --> Out["Incident Triage + Webhooks (Slack/VMS) + Printable PDF Report + SHA-256 Audit Chain"]
  Exec --> Out
```

---

## Modular Architecture & Verified Engineering Results

Every component is cleanly separated with zero duplicate UIs, verified independently in GitHub Actions CI, and pinned into the flagship `skycrew-ai` product via immutable GitHub archive URLs:

| Repository | Product Role | Automated Tests & CI | Measured Results |
|---|---|---|---|
| **[`aryanhood/skycrew-ai`](https://github.com/aryanhood/skycrew-ai)** | **Flagship Unified Platform:** Human-first Satellite Live Ops + Fleet Admin UI, Multi-Dock Fleet Health, Map Dispatch, `HOVER / RTH / DIVERT`, RALP Auto-Divert, Patrol Schedules, Alarm Auto-Dispatch, RBAC, Incident Triage, Webhooks, Printable PDF Reports, Multi-Stage Docker & AWS Terraform | **37/37 pytest pass**, **0 Ruff errors**, Vite/TS build pass, GitHub Actions CI | **98.0% end-to-end accuracy** on frozen 50-mission `testset_v1` (`0` armed violations), **50/50** persisted & traced, **98.89%** SOP Hit@4, **96.67%** cited |
| **[`aryanhood/skycrew`](https://github.com/aryanhood/skycrew)** | **Headless Flight, Safety & PX4 Core Engine:** Deterministic safety rules, MAVSDK PX4 SITL with DAA Hold+Resume, zero-latency local SQLite FTS5 SOP store (`SOP_STORE_BACKEND=local`) + Pinecone option, `RemoteAerialVlmClient`, SQLite/Audit Ledger, QGC/MAVLink/GeoJSON/ROS 2 Exporters, AWS ECS Fargate | **83/83 pytest pass**, **0 Ruff errors**, Docker build check, GitHub Actions CI | **85.28 m** live AWS PX4 SITL flight, **98.9%** local FTS5 Recall@5 (`0.149 ms/query`, zero network), **96.0%** RAG eval on 100 queries |
| **[`aryanhood/drone-agent`](https://github.com/aryanhood/drone-agent)** (`dynamic-envelope`) | **4D Airspace Deconfliction & RALP Diversion Engine:** Velocity-scaled strategic ADS-B well-clear (60 s lookahead, `ALTITUDE_STEP_DOWN`, `DIVERT_ALTERNATE_PAD`), tactical segment-checked NFZ/ceiling detouring & rejoin validation, wind-aware `select_alternate_landing_pad`, hardened DJI Cloud API OSD ingestion | **40/40 pytest pass**, **0 Ruff errors**, `ruff format` pass, Python 3.11 & 3.12 CI | **100 evaluations in 17.69 ms (~5,653 Hz)**; validates full cruise + descent segments against perimeter, NFZs, wind limits, and battery reserve |
| **[`aryanhood/aerial-vlm`](https://github.com/aryanhood/aerial-vlm)** | **Industrial Aerial Triage & Vision Service:** Fine-tuned `Qwen2-VL-2B-Instruct` (4-bit QLoRA on VisDrone) serving hardened `POST /v1/triage` (zone severity + patrol-over-patrol change summaries) and `POST /v1/analyze` (strict JSON) with `Dockerfile` | **29/29 CPU tests pass** (`1` torch-only skipped on CPU), **0 Ruff errors**, Python 3.11 & 3.12 CI | **100.00% valid strict JSON** across 36 VisDrone frames (up from `8.33%` base), **40.03 total MAE** (`4.90 s/img`), **-51.7% T4 VRAM** (`4405.0 → 2126.3 MB`) |

*(Total verified automated tests across all four codebases: **189 passing tests**, **0 lint errors**, **4/4 green GitHub Actions CI pipelines**.)*

---

## Quickstart: Run the Complete Product

### Full-Stack Docker Compose (UI + API + PX4 SITL + Optional AerialVLM)
```bash
git clone https://github.com/aryanhood/skycrew-ai.git
cd skycrew-ai
cp .env.example .env

# Full-stack Live Ops + Fleet Admin UI on http://127.0.0.1:8000 with PX4 SITL
docker compose up -d --build

# Optional: include the AerialVLM /v1/triage & /v1/analyze container on :8001
docker compose --profile vlm up -d --build
```

### Local Development (Python 3.12 + React/Vite)
```powershell
# Backend
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
.\.venv\Scripts\uvicorn.exe skycrew_ai.api:app --port 8000

# Frontend (second terminal)
cd frontend && npm ci && npm run dev
# Open http://localhost:5173
```

### AWS ECS Fargate Deployment (`ap-south-1`)
```bash
cd skycrew-ai
terraform -chdir=infra/aws init
terraform -chdir=infra/aws apply
# Tear down between demos:
terraform -chdir=infra/aws destroy
```

---

## Honest Scope & Engineering Boundaries

- **Simulation only:** Flights execute in `SimFlightClient` or headless PX4 SITL (`px4io/px4-sitl:v1.18.0`); no live physical drone or physical dock actuator is controlled.
- **Vision mode & detector tradeoff:** In production industrial sites, fast edge detectors (YOLO/RT-DETR) handle 30 FPS object localization while VLMs provide semantic triage and patrol-over-patrol change summaries. Without a live GPU server (`VISION_PROVIDER=remote` + `AERIAL_VLM_URL`), offline triage uses real `aerial-vlm` benchmark samples and explicitly surfaces dense-crowd under-counting caveats.
- **Simulated external feeds:** Intruder tracks, dock telemetry faults, and perimeter alarm triggers are driven via API/drill workflows rather than live ADS-B receivers or physical VMS hardware.
- **Lightweight local role switching:** `Shift Operator`, `Chief Pilot`, and `Fleet Admin` RBAC headers demonstrate role-gated governance and signed audit trails; production deployment pairs this with enterprise SSO/OIDC (Okta/Azure AD).

---

## Tech Stack

`Python 3.12` · `FastAPI` · `React 19` · `TypeScript` · `Vite` · `Leaflet (Esri World Imagery)` · `LangGraph` · `Gemini API` · `Qwen2-VL-2B (QLoRA / PEFT / bitsandbytes)` · `PyTorch` · `SQLite FTS5 & SHA-256 Audit Ledger` · `Pinecone` · `MAVSDK` · `PX4 SITL` · `LangSmith` · `Pydantic v2` · `Docker` · `Terraform` · `AWS ECS Fargate` · `GitHub Actions`

Author: **Aryan Hood** · [GitHub](https://github.com/aryanhood) · [LinkedIn](https://www.linkedin.com/in/aryanhood/)
