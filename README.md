# SkyCrew Platform

Open-source autonomous Drone-in-a-Box (DiaB) operations platform for industrial inspection and site security. Combines multi-dock mission planning, deterministic airspace safety, 4D obstacle avoidance, regulatory compliance gates, aerial vision triage, and PX4 SITL simulation.

[![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/aryanhood/skycrew/blob/main/LICENSE)

![SkyCrew Live Operations — Bhadla Solar Park](assets/map_bhadla_solar_grid.png)

---

## Features

- **Live Operations Map:** Full-bleed satellite map (`Esri World Imagery` / `OSM`) with multi-dock fleet status, click-to-dispatch, lawnmower thermal grid sweeps, dock-to-dock relay, and `HOVER` / `RTH` / `DIVERT` controls.
- **Deterministic Safety & 4D DAA:** Pure-Python geofence, temporary No-Fly Zone, altitude ceiling, wind, and battery rules paired with a 4D Detect-and-Avoid solver (`dynamic-envelope`) and dock-first mid-flight diversion (powered alternate dock before unpowered RALP pad).
- **Harsh-Environment Dock Preflight:** Evaluates lid state, battery temperature (`45°C` cap, `<32°C` charging lockout with cooldown ETA), desert dust (`PM10`), visibility, wind gusts, lightning radius, power/UPS, RTK/fiducial lock, and IEC TS 62446-3 solar irradiance (`>= 600 W/m²`).
- **Regulatory Compliance & Audit:** Pre-flight airspace clearance gates (DGCA Green/Yellow/Red + DigitalSky PA, FAA Part 108/LAANC, EASA SORA), aircraft UIN/TIS/battery-cycle registries, pilot license/duty checks, digital flight logbook, and SHA-256 hash-chained audit ledger.
- **Mission Execution & Exports:** Runs on `SimFlightClient` or headless PX4 SITL via MAVSDK, with background patrol scheduling, weather/irradiance auto-retry, printable HTML/PDF flight reports, webhook alerts, and exports to **DJI WPML (`.kmz`)**, **QGroundControl (`.plan`)**, **MAVLink WPL 110**, **GeoJSON**, and **ROS 2 `Path`**.
- **Aerial Vision & Triage:** Fine-tuned `Qwen2-VL-2B-Instruct` (4-bit QLoRA) serving `POST /v1/analyze`, `POST /v1/triage/solar`, `POST /v1/triage/refinery`, and `POST /v1/triage/batch`.

<details>
<summary>More screenshots (Compliance Logbook, Dock-First Diversion, Rotterdam Ops, 4D DAA Zoom, AWS PX4 Demo)</summary>

![Fleet Admin Compliance and Logbook](assets/map_admin_compliance.png)
*Fleet Admin compliance gate (DGCA Yellow PA, Aircraft UIN, Pilot RPC, digital flight logbook, and SHA-256 audit chain).*

![Dock-First Mid-Flight Diversion](assets/map_divert_dock_first.png)
*Automatic mid-flight diversion from a jammed dock (`Dock 1`) to the nearest healthy powered dock (`Dock 2`).*

![Rotterdam Petrochemical Terminal](assets/map_satellite_overview.png)
*Industrial security operations view with multi-dock status, temporary NFZs, and incident triage.*

![40 m DAA Safety Envelope Zoom](assets/map_daa_zoom.png)
*40 m heading-aligned DAA safety box with 10/20 m clearance rings, CPA marker, and NFZ-safe detour.*

![Headless PX4 SITL Flight on AWS](https://raw.githubusercontent.com/aryanhood/skycrew/main/docs/demo.gif)
*Live headless PX4 SITL flight (`85.28 m`) executed on AWS ECS Fargate (`ap-south-1`).*

</details>

---

## Quick Start

### Docker Compose (Recommended)

Runs the full-stack UI + FastAPI backend on `http://127.0.0.1:8000` alongside headless PX4 SITL:

```bash
git clone https://github.com/aryanhood/skycrew-ai.git
cd skycrew-ai
cp .env.example .env

# Start UI + API (:8000) and PX4 SITL
docker compose up -d --build

# Optional: also start the local AerialVLM service (:8001)
docker compose --profile vlm up -d --build
```

### Local Development

**Requirements:** Python 3.12+, Node.js 20+

```bash
# 1. Backend (http://127.0.0.1:8000)
python3 -m venv .venv
source .venv/bin/activate        # Windows: .\.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
uvicorn skycrew_ai.api:app --port 8000

# 2. Frontend (http://localhost:5173)
cd frontend
npm ci
npm run dev
```

Open `http://localhost:5173` (dev) or `http://127.0.0.1:8000` (Docker).

---

## Architecture

```mermaid
flowchart LR
  UI["React Satellite UI / API / Scheduler"] --> Auth["Session Auth & RBAC"]
  Auth --> Gates["Regulatory Gate (DGCA / FAA / EASA) & Multi-Dock Health"]
  Gates -->|"Blocked"| Stop["Never Arms"]
  Gates -->|"Cleared"| Core["skycrew Core (Planner · Deterministic Safety · MAVSDK PX4 · Exporters)"]
  Core <--> DAA["drone-agent (4D CPA/TTC · Dock-First RALP · Fleet Deconfliction)"]
  Core --> VLM["aerial-vlm (POST /v1/triage & /v1/analyze)"]
  Core --> Store["SQLite WAL · Digital Logbook · SHA-256 Audit · Webhooks · PDF Reports"]
```

### Repositories

| Repository | Responsibility | Tests |
|---|---|---|
| [`aryanhood/skycrew-ai`](https://github.com/aryanhood/skycrew-ai) | Full-stack product: React UI, FastAPI, multi-dock health, compliance, scheduler, reports, Docker & AWS Terraform | 44 pytest · 98.0% frozen 50-case eval |
| [`aryanhood/skycrew`](https://github.com/aryanhood/skycrew) | Headless flight & safety core: LangGraph pipeline, MAVSDK PX4 SITL, local FTS5 / Pinecone SOP RAG, thermal grid planner, DJI WPML `.kmz` / QGC / MAVLink / GeoJSON / ROS 2 exporters | 93 pytest · 0 ruff errors |
| [`aryanhood/drone-agent`](https://github.com/aryanhood/drone-agent) | `dynamic-envelope`: 4D CPA/TTC obstacle avoidance, strategic ADS-B well-clear, dock-first RALP diversion, multi-drone deconfliction, DJI Cloud OSD parser | 52 pytest · 100 evals in 17.7 ms |
| [`aryanhood/aerial-vlm`](https://github.com/aryanhood/aerial-vlm) | Fine-tuned `Qwen2-VL-2B` (4-bit QLoRA) inference server (`/v1/analyze`, `/v1/triage/solar`, `/v1/triage/refinery`, `/v1/triage/batch`) | 41 CPU pytest · 100% valid JSON (36 VisDrone) |

---

## Configuration

Copy `.env.example` to `.env` in `skycrew-ai`. All offline features work with zero API keys.

| Variable | Default | Description |
|---|---|---|
| `FLIGHT_PROVIDER` | `sim` | `sim` (in-memory) or `px4` (MAVSDK PX4 SITL) |
| `MAVSDK_ADDRESS` | `udpout://127.0.0.1:14580` | PX4 MAVLink endpoint when `FLIGHT_PROVIDER=px4` |
| `VISION_PROVIDER` | `aerial_vlm_sample` | `aerial_vlm_sample` (offline benchmark replay) or `remote` (`AERIAL_VLM_URL`) |
| `AERIAL_VLM_URL` | — | Base URL for `aerial-vlm` server (e.g. `http://127.0.0.1:8001`) |
| `SOP_STORE_BACKEND` | `local` | `local` (zero-latency SQLite FTS5) or `pinecone` |
| `SKYCREW_ENFORCE_AUTH` | `0` | Set `1` to enforce fail-closed Bearer session auth on all routes |
| `GEMINI_API_KEY` | — | Optional: enables live Gemini LLM planning and RAG verification |
| `LANGSMITH_API_KEY` | — | Optional: enables LangSmith trace export |

---

## Running Tests

```bash
# Unified platform + frozen 50-mission benchmark
cd skycrew-ai && pytest -v && python eval/run_eval.py --mode flow

# Headless core engine
cd skycrew && pytest tests/skycrew -v

# 4D Detect-and-Avoid library
cd drone-agent && pytest -v

# Vision inference & triage service
cd aerial-vlm && pytest -v
```

---

## Scope & Limitations

- **Simulation only:** Flights execute against `SimFlightClient` or headless PX4 SITL; no live physical drone or dock actuator is commanded directly.
- **Offline vision mode:** Without a live GPU server (`VISION_PROVIDER=remote`), offline inspection uses measured `aerial-vlm` benchmark samples rather than real-time camera inference.
- **External feeds:** Airspace clearances (DigitalSky/LAANC/SORA), weather sensors, and CMMS tickets are modeled locally via REST APIs and SQLite for reproducible operation; live hardware/enterprise deployments connect these endpoints to external providers.
- **AWS infrastructure:** Terraform configs in `infra/aws/` provision ECS Fargate + API Gateway on demand and are kept torn down between demos.

---

## License

MIT — see [LICENSE](https://github.com/aryanhood/skycrew/blob/main/LICENSE).
