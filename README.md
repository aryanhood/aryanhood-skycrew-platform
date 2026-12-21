# SkyCrew Platform

**Applied AI for Autonomous Drone-in-a-Box Operations — built for real field physics, real aviation laws, and real human teams.**

Running autonomous drones at a 2.4 km² **Rajasthan desert solar park** (48°C heat, Thar dust storms, DGCA Yellow-zone DigitalSky clearances, IEC TS 62446-3 thermal inspection, SAP PM work orders) or a 24/7 **European petrochemical terminal** (EASA SORA airspace, crane NFZs, security alarm dispatch) is not a chatbot demo. **SkyCrew Platform** puts AI agents to work *behind* calm, zero-jargon human controls—backed by deterministic aviation safety, real regulatory compliance gates, harsh-environment dock physics, multi-battery grid execution, and live fleet scheduling.

> **Repository role:** This repository is the **README-only product & architecture hub** for the SkyCrew Platform. All production source code, automated test suites (**230 passing tests**), Docker stacks, Terraform configs, and CI pipelines live in the four focused repositories below.

---

## Multi-Industry Live Product Walkthrough

### 1. Utility-Scale Solar O&M — Bhadla Solar Park, Rajasthan (`IEC TS 62446-3` + `DGCA India`)
Real Esri satellite imagery of solar arrays with **3 surveyed GPS docks**, `Alt Pad (RALP)`, `HV Switchyard 220kV NFZ`, live per-dock desert telemetry (`SoC 92%`, `Temp 38°C`, `Irr 860 W/m²`, `PM10 110`), **DGCA YELLOW · DigitalSky PA Verified** badge, a multi-battery **Lawnmower Thermal Grid** (`25 m AGL`, `2.2 cm/px GSD`, `Leg 1/3 Complete — Resume Leg 2`), and **IEC TS 62446-3 Solar Thermal Triage** (`Class 3 Hotspot Bypass Diode · ΔT 24.8°C`) creating an **SAP PM CMMS work order** in one click.

![Bhadla Solar Park Rajasthan Multi-Dock Thermal Grid](assets/map_bhadla_solar_grid.png)

### 2. Regulator-Ready Compliance & Mandatory Digital Logbook (`Fleet Admin` · PIN-Authenticated)
Even the fleet admin is a human—not a DevOps debugger. Switching to `Chief Pilot` or `Fleet Admin` requires real HMAC-SHA256 PIN sign-in and surfaces every legal preflight requirement in plain English:
- **Airspace Preflight Gate:** DGCA India Green/Yellow/Red + DigitalSky PA Ref (`DS-PA-RJ-2026-8841`), FAA Part 108/LAANC, EASA SORA, or CAAS Permit—deterministically blocking non-compliant flights before arming.
- **Aircraft & Pilot Registries:** UIN (`IN-UIN-RJ-0421`), Remote ID status, lifetime Airframe Time-in-Service (`18.4h / 50h` maintenance lock), battery cycle counter (`43 / 300` retirement lock), Pilot RPC expiry, and shift duty-hour cap (`2.5h / 8h`).
- **7-Point Shift Preflight Checklist, Digital Flight Logbook & Tamper-Evident SHA-256 Audit Chain.**

![Fleet Admin Compliance and Mandatory Digital Flight Logbook](assets/map_admin_compliance.png)

### 3. Dock-First Mid-Flight Diversion (`Dock 1 Lid Jam → Powered Dock 2`)
If `Dock 1`'s lid jams while the drone is airborne, returning to a jammed dock is catastrophic—and landing on an unpowered concrete pad strands the aircraft. SkyCrew evaluates wind vectors, 50°C density-altitude battery derating, and NFZ-safe segments to **divert first to the nearest healthy, unoccupied powered dock (`Dock 2`)** so the drone can recharge, falling back to **`Alt Pad (RALP)`** only when no alternate dock is reachable. Training drills are explicitly badged `[DRILL]`.

![Dock-First Mid-Flight Diversion to Powered Dock 2](assets/map_divert_dock_first.png)

### 4. 24/7 Industrial Security — Rotterdam Petrochemical Terminal (`EASA SORA`)
The exact same platform adapts seamlessly to petrochemical refineries, ports, and utilities—switching site-aware quick missions (`Perimeter Patrol`, `Flare Stack Check`, `Dock 1 → Dock 2 Relay`), multi-dock map pins, unmistakable **`HOVER / RTH / DIVERT`** controls, clean airspace verification (zero fake intruders on normal patrols), Security/VMS incident triage, and print-ready **Flight & Incident Reports (PDF)**.

![Rotterdam Petrochemical Terminal Live Operations](assets/map_satellite_overview.png)

### 5. Strategic & Tactical 4D Airspace Deconfliction (`dynamic-envelope`)
Close-up of the moving 40 m safety box during a `[DRILL]` intruder scenario: 10 m / 20 m clearance rings, predicted Closest Point of Approach (`✕`), and NFZ-checked avoidance detour & rejoin leg. Manned/ADS-B traffic automatically escalates to velocity-scaled 60 s strategic well-clear (`ALTITUDE_STEP_DOWN` / `DIVERT_ALTERNATE_PAD`).

![40 m 4D Detect-and-Avoid Safety Envelope Close-Up](assets/map_daa_zoom.png)

### 6. Live Headless PX4 SITL Flight on AWS ECS Fargate
Replay of a real autonomous flight (`85.28 m`) executed against headless PX4 SITL on AWS (`ap-south-1`).

![SkyCrew live AWS PX4 mission demo](https://raw.githubusercontent.com/aryanhood/skycrew/main/docs/demo.gif)

---

## End-to-End Platform Architecture

```mermaid
flowchart LR
  Trig["Triggers (Map Click · Thermal Grid · Live Scheduler · Weather/Irradiance Retry · Alarm Webhook)"] --> Auth["Signed Session Auth & Fail-Closed RBAC (Operator / Chief Pilot / Admin)"]
  Auth --> Legal["Regulatory Gate (DGCA DigitalSky PA · FAA Part 108 · EASA SORA · UIN · RPC · TIS/Cycles)"]
  Legal -->|"Non-Compliant"| Block["Deterministic Block (Never Arms)"]
  Legal --> Dock["Harsh-Env Multi-Dock Gate (45°C Cap · HVAC Lockout · PM10 Dust · Wind/Lightning · >=600 W/m² IEC 62446-3 · Occupancy Lock)"]
  Dock -->|"NO_GO / Dust / Heat"| Block
  Dock -->|"Irradiance < 600 / High Wind"| Retry["Auto-Retry Queue (Resumes When Clear)"]
  Dock -->|"GO"| Plan["Mission Planner (Lawnmower Grid / Relay / Local FTS5 SOPs / Pinecone)"]
  Plan --> Safe["Deterministic Python Safety & Chief Pilot HITL"]
  Safe -->|"BLOCKED / Timeout"| Block
  Safe -->|"Cleared"| Exec["Flight Executor (SimFlightClient / PX4 MAVSDK + Multi-Battery Checkpointing)"]
  Exec <-->|"Strategic ADS-B + Tactical DAA + Dock-First RALP + Fleet Deconfliction"| Daa["drone-agent (dynamic-envelope)"]
  Exec -->|"Survey Frames"| Vlm["aerial-vlm (/v1/triage/solar · /v1/triage/refinery · /v1/triage/batch · /v1/analyze)"]
  Vlm --> Out["CMMS Work Orders (SAP PM/ServiceNow) · DJI WPML .kmz · PDF Report · Digital Logbook · SHA-256 Audit"]
```

---

## Modular Repositories & Verified Engineering Results

Each repository has a single clean responsibility, zero duplicate UIs, independent GitHub Actions CI, and immutable tarball pinning into the flagship `skycrew-ai` product:

| Repository | Role in Final Product | Automated Tests & CI | Measured Results |
|---|---|---|---|
| **[`aryanhood/skycrew-ai`](https://github.com/aryanhood/skycrew-ai)** | **Flagship Unified Platform:** Human-first Multi-Industry Live Ops + Fleet Admin UI, HMAC PIN Auth & Fail-Closed RBAC, DGCA/FAA/EASA Compliance & Digital Logbook, Harsh-Env 3-Dock Fleet + IEC 62446-3 Gate, Live Scheduler & Retry Worker, Dock-First Diversion, Relay, Thermal Grid + Multi-Battery Resume, CMMS & PDF Reports, Multi-Stage Docker & AWS Terraform | **44/44 pytest pass**, **0 Ruff errors**, Vite/TS build pass, GitHub Actions CI | **98.0% end-to-end accuracy** on frozen 50-mission `testset_v1` (`0` armed violations), **50/50** persisted & traced, **98.89%** SOP Hit@4, **96.67%** cited |
| **[`aryanhood/skycrew`](https://github.com/aryanhood/skycrew)** | **Headless Flight, Safety & PX4 Core Engine:** DJI WPML 1.0.2 `.kmz` + QGC/MAVLink/GeoJSON/ROS 2 exporters, deterministic Lawnmower Thermal Grid & Corridor generator (`2.22 cm/px` GSD), multi-battery splitting, 5 unified site presets (incl. 2.4 km² Bhadla Solar), local SQLite FTS5 SOP store + Pinecone, MAVSDK PX4 (`goto_location`, `TAKE_PHOTO`, DAA Hold+Resume) | **93/93 pytest pass**, **0 Ruff errors**, Docker build check, GitHub Actions CI | **85.28 m** live AWS PX4 SITL flight, **98.9%** local FTS5 Recall@5 (`0.149 ms/query`, zero network), **96.0%** RAG eval on 100 queries |
| **[`aryanhood/drone-agent`](https://github.com/aryanhood/drone-agent)** (`dynamic-envelope`) | **4D Airspace Deconfliction & Dock-First RALP Engine:** Dock-first diversion priority (powered dock before unpowered RALP), wind-vector + 50°C desert density-altitude battery derating, exact polygon-edge perimeter checks, velocity-scaled 60 s ADS-B strategic well-clear, multi-drone fleet deconfliction (`SOP-050`), DJI Cloud OSD parser | **52/52 pytest pass**, **0 Ruff errors**, `ruff format` pass, Python 3.11 & 3.12 CI | **100 evaluations in 17.69 ms (~5,653 Hz)**; zero concave perimeter clipping; wind & desert heat battery derating |
| **[`aryanhood/aerial-vlm`](https://github.com/aryanhood/aerial-vlm)** | **Multi-Domain Industrial Triage & Vision Service:** Fine-tuned `Qwen2-VL-2B-Instruct` (4-bit QLoRA) + deterministic IEC TS 62446-3 solar thermal triage (distinguishing dust soiling from hot-cell / bypass-diode / string / inverter faults), refinery triage, 50-frame `/v1/triage/batch` deduplication, CMMS work-order payloads, & `/v1/analyze` | **41/41 CPU tests pass** (`1` torch-only skipped on CPU), **0 Ruff errors**, Python 3.11 & 3.12 CI | **100.00% valid strict JSON** across 36 VisDrone frames (up from `8.33%` base), **40.03 total MAE**, **-51.7% T4 VRAM** (`4405.0 → 2126.3 MB`) |

*(Total verified automated tests across all four codebases: **230 passing tests**, **0 lint errors**, **4/4 green GitHub Actions CI pipelines**.)*

---

## Quickstart: Run the Complete Product

### Full-Stack Docker Compose (UI + API + PX4 SITL + Optional AerialVLM)
```bash
git clone https://github.com/aryanhood/skycrew-ai.git
cd skycrew-ai
cp .env.example .env

# Full-stack Live Ops + Fleet Admin UI on http://127.0.0.1:8000 with PX4 SITL
docker compose up -d --build

# Optional: also start the local AerialVLM container on :8001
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
# Open http://localhost:5173 (Demo PINs: Operator 1100 · Chief Pilot 4421 · Fleet Admin 9901)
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

## Honest Scope & Field Boundaries

- **Simulation & software-in-the-loop:** Flights execute in `SimFlightClient` or headless PX4 SITL (`px4io/px4-sitl:v1.18.0`); live DJI Dock 2/3 MQTT hardware actuation is represented via DJI WPML `.kmz` mission export and DJI Cloud OSD ingestion rather than commanding a physical aircraft.
- **Regulatory & external feeds:** DGCA DigitalSky PA references, FAA LAANC/Part 108 permits, EASA SORA clearances, pyranometer irradiance, and dust PM10 telemetry are modeled and enforced deterministically in SQLite/API so real field workflows can be tested end-to-end; production deployment connects those interfaces to live DigitalSky/USSP APIs, weather stations, and enterprise OIDC/SSO.
- **Vision architecture honesty:** In production deployments, fast edge detectors (YOLO/RT-DETR) and radiometric R-JPEG thermal SDKs extract per-cell temperatures and bounding boxes at high FPS, while VLMs provide semantic triage and patrol-over-patrol summaries. Offline demo runs use real measured `aerial-vlm` benchmark samples and explicitly flag compliance/lighting caveats.

---

## Tech Stack

`Python 3.12` · `FastAPI` · `React 19` · `TypeScript` · `Vite` · `Leaflet (Esri World Imagery)` · `LangGraph` · `Gemini API` · `Qwen2-VL-2B (QLoRA / PEFT / bitsandbytes)` · `PyTorch` · `SQLite WAL + FTS5 + SHA-256 Audit Chain` · `Pinecone` · `DJI WPML .kmz` · `MAVSDK` · `PX4 SITL` · `LangSmith` · `Pydantic v2` · `Docker` · `Terraform` · `AWS ECS Fargate` · `GitHub Actions`

Author: **Aryan Hood** · [GitHub](https://github.com/aryanhood) · [LinkedIn](https://www.linkedin.com/in/aryanhood/)
