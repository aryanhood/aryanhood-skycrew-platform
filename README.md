# SkyCrew Platform

**End-to-end autonomous industrial drone operations platform** uniting plain-English mission planning, aviation SOP retrieval (RAG), dock health & preflight alerting, deterministic Python safety gates, durable human-in-the-loop (HITL) approvals, 4D Detect-and-Avoid (DAA), PX4 SITL flight execution, fine-tuned aerial vision (`Qwen2-VL-2B` QLoRA), standards-compliant mission exports, and a tamper-evident SHA-256 audit ledger.

> **Repository role:** This repository is the **README-only architectural & product hub** for the complete SkyCrew Platform. All production source code, test suites, Dockerfiles, Terraform stacks, and CI pipelines live in the four modular repositories below, pinned together by immutable commit archives.

---

## Operator Experience (Live Full-Stack Captures)

### 1. Full-Site Satellite Operations Map & Dock Readiness
Real Esri satellite imagery (`Rotterdam Petrochemical Terminal`, `PX4 Operations Yard`, `Mojave Solar`, `Singapore Port`) with the live **Dock GO / CAUTION / NO-GO** preflight indicator, complete planned route (`Dock → Waypoints → Dock`), executed green flight trajectory, red hatched No-Fly Zones, lime avoidance detour, honest camera state, and one-click mission exports (`QGC .plan`, `GeoJSON`, `ROS 2 Path`, `Report MD`).

![SkyCrew satellite operations overview](assets/map_satellite_overview.png)

### 2. Moving 40 m 4D Detect-and-Avoid Safety Envelope
Close-up of the heading-aligned 40 m × 40 m moving safety box (`dynamic-envelope`), 10 m / 20 m clearance rings, live intruder track (`Harbor UAV · 1.9 s to conflict`), predicted Closest Point of Approach (`✕`), and the NFZ-checked lateral avoidance detour & rejoin leg.

![40 m DAA safety box zoom](assets/map_daa_zoom.png)

### 3. Tamper-Evident Audit Chain, Observability & GPU Efficiency
Collapsible `Flight details` drawer exposing active runtime providers, token & USD cost telemetry, Tesla T4 4-bit VRAM savings (`-51.7%`), AWS Terraform readiness, and the live SHA-256 hash-chained `audit_ledger` (`VALID` + head hash).

![Audit chain and ops drawer](assets/map_audit_panel.png)

### 4. Headless PX4 SITL Flight on AWS ECS Fargate
Replay of a real end-to-end autonomous flight (`85.28 m`) executed against headless PX4 SITL on AWS (`ap-south-1`).

![SkyCrew live AWS PX4 mission demo](https://raw.githubusercontent.com/aryanhood/skycrew/main/docs/demo.gif)

---

## End-to-End Platform Architecture

```mermaid
flowchart LR
  Op["Operator (Satellite React UI / API / CLI)"] --> Dock["Dock Health & Preflight Gate (GO / CAUTION / NO-GO)"]
  Dock -->|"NO_GO (Lid Jam / Thermal / Link)"| Block["Deterministic Block (Never Arms)"]
  Dock -->|"GO / CAUTION"| Plan["Planner Agent (skycrew / skycrew-ai)"]
  Plan <-->|"65 SOPs & Mission Memory"| Rag["SOP RAG (TF-IDF / Pinecone)"]
  Plan --> Safe["Deterministic Python Safety Rules (Geofence, Temp NFZs, Ceiling, Wind, Battery)"]
  Safe -->|"BLOCKED"| Block
  Safe -->|"HIGH Risk"| Hitl["Durable Human Approval (SQLite + 5-min Timeout)"]
  Hitl -->|"Reject / Timeout"| Block
  Hitl -->|"Approved"| Exec["Flight Executor (SimFlightClient / PX4 SITL MAVSDK)"]
  Safe -->|"LOW Risk"| Exec
  Exec <-->|"40 m 4D CPA/TTC & Rejoin Check"| Daa["drone-agent (dynamic-envelope)"]
  Exec -->|"Link-Loss / Stop Drone"| Rth["Safe Auto-RTH & Abort"]
  Exec -->|"Attached Frame"| Vlm["aerial-vlm (POST /v1/analyze, Qwen2-VL-2B QLoRA)"]
  Vlm --> Out["Exporters (QGC .plan / MAVLink / GeoJSON / ROS 2) & SHA-256 Audit Ledger"]
  Exec --> Out
  Plan -.->|"Tokens, Cost & Traces"| Ls["LangSmith & /observability/metrics"]
```

---

## How the Four Repositories Fit Together

Each layer is maintained, tested, and verified independently via GitHub Actions CI, then unified into the final `skycrew-ai` product via pinned immutable archive URLs (requiring zero `git` inside slim production containers):

| Repository | Role in Final Product | Verified Tests & Lint | Key Measured Results |
|---|---|---|---|
| **[`aryanhood/skycrew-ai`](https://github.com/aryanhood/skycrew-ai)** | **Unified Final Product:** Full-stack FastAPI + Satellite-First React UI, Dock Health & Preflight Alerts, Durable HITL, Live Temp NFZs, Multi-Site Presets, Mission Exports, PX4/Sim & VLM Wiring, Multi-Stage Docker, AWS Terraform | **31/31 pytest pass**, **0 Ruff errors**, Vite/TS build pass, GitHub Actions CI | **98.0% end-to-end accuracy** on frozen 50-mission `testset_v1` (`0` armed on blocked/timeout/reject), **50/50** persisted & traced, **98.89%** SOP Hit@4, **96.67%** cited |
| **[`aryanhood/skycrew`](https://github.com/aryanhood/skycrew)** | **Core Multi-Agent Copilot & PX4 Engine:** 4-agent LangGraph (`Planner → Safety → HITL → Executor → Perception`), Pinecone RAG, MAVSDK PX4 SITL with DAA Hold+Resume, `RemoteAerialVlmClient`, SQLite/Audit Ledger, Exporters, Mission Control UI, AWS ECS Fargate | **78/78 pytest pass**, **0 Ruff errors**, React UI build pass, GitHub Actions CI | **85.28 m** live headless PX4 flight on AWS (`ap-south-1`), **96.0%** RAG accuracy (`100.0%` recall@5 on 100 queries), **115.9 MiB** total Docker Compose RAM |
| **[`aryanhood/drone-agent`](https://github.com/aryanhood/drone-agent)** (`dynamic-envelope`) | **4D Spatial Safety & Detect-and-Avoid:** Heading-aligned 40 m × 40 m × ±15 m safety box, analytic 4D CPA/TTC prediction, multi-obstacle & segment-level NFZ/ceiling geofence validation, NFZ-safe rejoin checks, DJI Cloud API OSD parser | **28/28 pytest pass**, **0 Ruff errors** (`ruff format --check` pass), Python 3.11 & 3.12 CI | **100 evaluations in 32.12 ms (~3,114 Hz)**; validates full detour & rejoin segments against perimeter, NFZs, altitude ceiling, and battery budget |
| **[`aryanhood/aerial-vlm`](https://github.com/aryanhood/aerial-vlm)** | **Fine-Tuned Aerial Vision Service:** Qwen2-VL-2B-Instruct fine-tuned with 4-bit QLoRA on 300 VisDrone training frames, served over hardened FastAPI `POST /v1/analyze` & `GET /health` with `Dockerfile` | **19/19 CPU tests pass** (`1` torch-only test cleanly skipped on CPU), **0 Ruff errors**, Python 3.11 & 3.12 CI | **100.00% valid strict JSON** across 36 VisDrone frames (up from `8.33%` base), **40.03 total MAE** (`4.90 s/img`, vs Gemini `45.67` MAE), **-51.7% T4 VRAM** (`4405.0 → 2126.3 MB`) |

*(Total verified offline automated tests across all four codebases: **156 passing tests**, **0 lint errors**.)*

---

## Complete Mission Lifecycle

1. **Dock Health & Preflight Gate (`GET /dock/health`, `POST /dock/telemetry`):** Evaluates dock lid state (`CLOSED`/`OPEN`/`JAMMED`), charger state & voltage, battery temperature, ambient wind, precipitation, RTK fix, and comms heartbeat age. Any `NO_GO` fault logs a `CRITICAL` alert and SHA-256 audit entry and blocks mission launch before arming.
2. **Plain-English Planning & SOP RAG (`POST /missions`, `POST /sops/query`):** Operator selects an industrial site preset (`GET /sites`) and enters an English mission request. The Planner searches 65 aviation SOPs and past mission memory to build waypoints and SOP citations.
3. **Deterministic Python Safety & Temporary NFZs (`POST /site/nfz`):** Pure Python rules (never overridable by the LLM) verify site perimeter containment, static & live temporary crane NFZs, 120 m AGL ceiling, battery reserve, and wind limits.
4. **Durable Human-in-the-Loop Approval (`POST /missions/{id}/decision`):** High-risk missions pause and persist approval context + 5-minute deadline in SQLite (surviving server restarts). Rejecting or letting the timer expire guarantees the aircraft never arms.
5. **Autonomous Flight, 4D DAA & Failsafes (`POST /missions/{id}/abort`):** Executes via `SimFlightClient` or live PX4 SITL (`FLIGHT_PROVIDER=px4`, `MAVSDK_ADDRESS`). Continuously evaluates obstacle tracks via `dynamic-envelope`, verifying both entry and rejoin legs stay clear of NFZs before detouring, and triggers safe Auto-RTH on operator abort or radio link loss.
6. **Aerial VLM Inspection (`POST /v1/analyze`):** Inspects attached drone photos via live `aerial-vlm` (`VISION_PROVIDER=remote` + `AERIAL_VLM_URL`) or explicitly labeled offline benchmark replay, preserving strict JSON counts (`people_count`, `vehicle_count`, `two_wheeler_count`, `total_objects`, `lighting`).
7. **Standards Exports & Compliance Audit (`GET /missions/{id}/export/{fmt}`, `GET /audit/verify`):** Exports any mission to **QGroundControl `.plan`**, **MAVLink WPL 110**, **GeoJSON**, **ROS 2 `nav_msgs/msg/Path`**, or a **Markdown/JSON compliance report** stamped with the verified SHA-256 `head_hash`.

---

## Quickstart: Run the Final Product

### Option A — Full-Stack Docker Compose (Unified UI + API + PX4 SITL + Optional AerialVLM)
```bash
git clone https://github.com/aryanhood/skycrew-ai.git
cd skycrew-ai
cp .env.example .env

# Full-stack UI + FastAPI on http://127.0.0.1:8000 alongside headless PX4 SITL
docker compose up -d --build

# Optional: also start the local AerialVLM /v1/analyze container on :8001
docker compose --profile vlm up -d --build
```

### Option B — Local Development (Backend + Hot-Reload Satellite UI)
```powershell
# Backend (Python 3.12)
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
.\.venv\Scripts\uvicorn.exe skycrew_ai.api:app --port 8000

# Frontend (React + TypeScript + Vite) in a second terminal
cd frontend
npm ci
npm run dev
# Open http://localhost:5173
```

### Option C — Run Tests & Frozen Benchmarks Independently
```bash
# 1. Unified platform + frozen 50-mission benchmark
cd skycrew-ai && pytest -v && python eval/run_eval.py --mode all

# 2. Core multi-agent PX4 copilot
cd skycrew && pytest tests/skycrew -v

# 3. 4D Detect-and-Avoid module
cd drone-agent && pytest -v

# 4. AerialVLM inference service & schema tests
cd aerial-vlm && pytest -v
```

### Option D — Deploy to AWS ECS Fargate (`ap-south-1`)
```bash
cd skycrew-ai
terraform -chdir=infra/aws init
terraform -chdir=infra/aws apply
# Destroy between demos to avoid idle AWS charges:
terraform -chdir=infra/aws destroy
```

---

## Honest Scope & Engineering Boundaries

- **Simulation only:** All flights run against `SimFlightClient` or headless PX4 SITL (`px4io/px4-sitl:v1.18.0`); no physical aircraft is controlled.
- **Synthetic SOPs & frozen benchmark:** All 65 SOPs are synthetic and `eval/testset_v1.json` (50 missions) + `eval/test_queries_100.json` (100 queries) are controlled evaluation sets kept frozen for reproducible regression checks.
- **Vision mode transparency:** Without a live GPU server (`VISION_PROVIDER=remote` + `AERIAL_VLM_URL`), `skycrew-ai` displays an honest empty state when no photo is attached and explicitly labels offline benchmark replay counts as demo data. Dense VisDrone crowds exhibit known under-counting bias (`-72.22` bright / `-78.56` darker MAE in `aerial-vlm` 4-slice benchmarks), which is surfaced directly in the UI.
- **Simulated intruder traffic & dock telemetry:** Intruder aircraft tracks and dock health telemetry updates are driven by deterministic test/API inputs rather than live ADS-B or physical dock hardware.
- **AWS stack lifecycle:** ECS Fargate + API Gateway resources are provisioned on demand via Terraform and torn down between demos.

---

## Tech Stack

`Python 3.12` · `FastAPI` · `React 19` · `TypeScript` · `Vite` · `Leaflet (Esri World Imagery)` · `LangGraph` · `Gemini API` · `Qwen2-VL-2B (QLoRA / PEFT / bitsandbytes)` · `PyTorch` · `Pinecone` · `SQLite (SHA-256 Audit Chain)` · `MAVSDK` · `PX4 SITL` · `LangSmith` · `Pydantic v2` · `Docker` · `Terraform` · `AWS ECS Fargate` · `GitHub Actions`

Author: **Aryan Hood** · [GitHub](https://github.com/aryanhood) · [LinkedIn](https://www.linkedin.com/in/aryanhood/)
