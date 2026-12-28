# SkyCrew Platform

Open-source autonomous Drone-in-a-Box (DiaB) operations platform for industrial inspection and site security. Combines multi-dock mission planning, deterministic airspace safety, 4D obstacle avoidance, regulatory compliance gates, aerial vision triage, and PX4 SITL simulation.

[![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

![SkyCrew Live Operations — Bhadla Solar Park](assets/map_bhadla_solar_grid.png)

---

## Features

- **Live Operations Map (`skycrew-ai`, private):** Full-bleed satellite map (`Esri World Imagery` / `OSM`) with multi-dock fleet status, click-to-dispatch, lawnmower thermal grid sweeps, dock-to-dock relay, live drill indicator, and guarded `HOVER` / `RTH` / `DIVERT` controls.
- **Deterministic Safety & 4D DAA (`skycrew` + `drone-agent`):** Pure-Python geofence (including concave boundary leg checks), temporary No-Fly Zone, altitude ceiling, wind, and battery rules paired with a 4D Detect-and-Avoid solver (`dynamic-envelope` with exact cylindrical well-clear, traffic-checked dock-first diversion, and NFZ-safe fleet stratification).
- **Zero-LLM Industrial Mission Planners (`skycrew`):** Deterministic lawnmower thermal grid (`POST /missions/grid`) and linear corridor (`POST /missions/corridor`) planners with battery splitting and exports to **DJI WPML (`.kmz`)**, **QGroundControl (`.plan`)**, **MAVLink WPL 110**, **GeoJSON**, and **ROS 2 `Path`**.
- **Harsh-Environment Dock Preflight & Regulatory Compliance (`skycrew-ai`, private):** Evaluates lid state, battery temperature (`45°C` cap, `<32°C` charging lockout with cooldown ETA), desert dust (`PM10`), wind gusts, lightning radius, RTK/fiducial lock, IEC TS 62446-3 solar irradiance (`>= 600 W/m²`), DGCA/FAA/EASA clearance gates, digital flight logbook, and SHA-256 hash-chained audit ledger.
- **Mission Execution & HITL (`skycrew`):** 4-agent LangGraph pipeline (`Planner -> Safety -> HITL -> Executor -> Perception`) with SQLite-persisted HITL checkpoints, live `POST /missions/{id}/abort`, offline-first SQLite FTS5 SOP search (`SOP_STORE_BACKEND=local`), and headless PX4 SITL execution via MAVSDK.
- **Aerial Vision & Industrial Triage (`aerial-vlm`):** Fine-tuned `Qwen2-VL-2B-Instruct` (4-bit QLoRA) image inference on `POST /v1/analyze` and `POST /v1/triage` (including port/maritime zones `berth_quay` and `container_yard`), paired with deterministic IEC/telemetry rule engines on `POST /v1/triage/solar`, `POST /v1/triage/refinery`, and `POST /v1/triage/batch`.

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

## Quick Start (Public Open-Source Stack)

All three core repositories (`skycrew`, `drone-agent`, `aerial-vlm`) are public and work locally offline-first without Pinecone or LangSmith accounts.

### 1. Run `skycrew` Core + PX4 SITL via Docker Compose

```bash
git clone https://github.com/aryanhood/skycrew.git
cd skycrew
cp .env.example .env
# Set SKYCREW_API_KEY in .env (SOP_STORE_BACKEND defaults to local SQLite FTS5)

# Start headless SkyCrew API (:8000) and PX4 SITL
docker compose up -d --build

# Optional: also start the local AerialVLM service (:8001)
docker compose --profile vlm up -d --build
```

Open `http://127.0.0.1:8000/docs` for Swagger API docs (including zero-LLM `POST /missions/grid`, `POST /missions/corridor`, and `GET /missions/{id}/export/kmz`).

### 2. Local Development (Python 3.12+)

```bash
# Headless flight & safety core
git clone https://github.com/aryanhood/skycrew.git
cd skycrew
python3.12 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
export SKYCREW_API_KEY=dev-local-key
uvicorn skycrew.api:app --port 8000
```

### 3. Full Satellite Map Console (`aryanhood/skycrew-ai` — Private)

> **Note:** [`aryanhood/skycrew-ai`](https://github.com/aryanhood/skycrew-ai) (the React satellite console shown in the screenshots above) is currently a **private repository** (request access from the maintainer). If you have access:
> ```bash
> git clone https://github.com/aryanhood/skycrew-ai.git
> cd skycrew-ai && cp .env.example .env
> docker compose up -d --build
> ```

---

## Architecture

```mermaid
flowchart LR
  UI["React Satellite UI (skycrew-ai, private) / API / CLI"] --> Auth["Auth & RBAC"]
  Auth --> Gates["Regulatory Gate (DGCA / FAA / EASA) & Multi-Dock Health"]
  Gates -->|"Blocked"| Stop["Never Arms"]
  Gates -->|"Cleared"| Core["skycrew Core (LangGraph · Deterministic Safety · MAVSDK PX4 · Exporters)"]
  Core <--> DAA["drone-agent (4D CPA/TTC · Dock-First RALP · Fleet Deconfliction)"]
  Core --> VLM["aerial-vlm (VLM /v1/triage & /v1/analyze · Rule Triage /solar & /refinery)"]
  Core --> Store["SQLite WAL · HITL Checkpoints · SHA-256 Audit · Local FTS5 SOPs"]
```

### Repositories

| Repository | Visibility | Responsibility | Verified Checks |
|---|---|---|---|
| [`aryanhood/skycrew`](https://github.com/aryanhood/skycrew) | Public | Headless flight & safety core: LangGraph pipeline, SQLite HITL checkpoints, MAVSDK PX4 SITL, local FTS5 / Pinecone SOP RAG, zero-LLM grid/corridor planners, DJI WPML `.kmz` / QGC / MAVLink / GeoJSON / ROS 2 exporters | 119 pytest · 0 ruff errors |
| [`aryanhood/drone-agent`](https://github.com/aryanhood/drone-agent) | Public | `dynamic-envelope`: exact 4D cylindrical well-clear, velocity-scaled ADS-B, traffic-checked dock-first RALP diversion, NFZ-safe multi-drone deconfliction, DJI Cloud OSD parser | 60 pytest · >2,000 Hz |
| [`aryanhood/aerial-vlm`](https://github.com/aryanhood/aerial-vlm) | Public | `Qwen2-VL-2B` (4-bit QLoRA) image inference (`/v1/analyze`, `/v1/triage`) with GPU concurrency lock, plus deterministic telemetry/IEC rule triage (`/v1/triage/solar`, `/v1/triage/refinery`, `/v1/triage/batch`) | 52 CPU pytest · 100% valid JSON (36 VisDrone) |
| [`aryanhood/skycrew-ai`](https://github.com/aryanhood/skycrew-ai) | Private *(request access)* | Full-stack web console: React satellite UI, FastAPI, multi-dock health, compliance logbook, scheduler, reports, Docker & AWS Terraform | 47 pytest · 98.0% frozen 50-case eval |

---

## Configuration

Copy `.env.example` to `.env` in `skycrew`. Offline features (local SQLite FTS5 SOP search, deterministic safety, zero-LLM grid/corridor planners, and mission exporters) work with only `SKYCREW_API_KEY`.

| Variable | Default | Description |
|---|---|---|
| `SKYCREW_API_KEY` | *(required)* | API key for operational FastAPI routes (`X-API-Key`) |
| `SOP_STORE_BACKEND` | `local` | `local` (zero-latency SQLite FTS5) or `pinecone` |
| `MAVSDK_ADDRESS` | `udpout://127.0.0.1:14580` | PX4 MAVLink endpoint |
| `VISION_BACKEND` | `gemini` | `gemini` (remote Gemini VLM) or `aerial_vlm` (`AERIAL_VLM_URL`) |
| `AERIAL_VLM_URL` | — | Base URL for `aerial-vlm` server (e.g. `http://127.0.0.1:8001`) |
| `GEMINI_API_KEY` | — | Optional: enables live Gemini LLM planning and RAG QA |
| `LANGSMITH_API_KEY` | — | Optional (opt-in): enables LangSmith trace export |

---

## Running Tests

```bash
# Headless core engine + cross-repo contracts
cd skycrew && pytest tests/skycrew -v

# 4D Detect-and-Avoid library
cd drone-agent && pytest -v

# Vision inference & triage service (CPU suite)
cd aerial-vlm && pytest -v

# Full-stack web console (if you have access to private skycrew-ai)
cd skycrew-ai && pytest -v && python eval/run_eval.py --mode flow
```

---

## Scope & Honest Disclosures

- **Simulation only:** Flights execute against headless PX4 SITL (`px4io/px4-sitl:v1.18.0`) or `SimFlightClient`; no live physical drone or dock actuator is commanded directly.
- **Vision inference vs. deterministic triage rules:** In `aerial-vlm`, `Qwen2-VL-2B` image inference runs on `POST /v1/analyze` and `POST /v1/triage`. `POST /v1/triage/solar` and `POST /v1/triage/refinery` are **deterministic telemetry/IEC rule engines** over structured JSON metrics (no image inference).
- **Camera & VLM benchmark scope:** PX4 SIH has no onboard camera; perception evaluates stored VisDrone2019-DET-val frames (CC BY-NC-SA 3.0). Only 36 images were benchmarked; `"darker"` is brightness-sorted rather than true night/thermal, outputs vary across runs, and deterministic Safety **never** depends on VLM output.
- **Synthetic SOP RAG eval:** The 65 SOPs and 100 RAG queries are synthetic; the 96% QA score is a pipeline sanity check on AI-written questions, not real-world accuracy.
- **Simulated battery drain:** PX4 SIH simulated battery drains unrealistically fast; `--min-battery-rth 80` is threshold-triggered on simulated battery, separate from the real mid-flight operator-abort RTH test.
- **External feeds & AWS:** Airspace clearances (DigitalSky/LAANC/SORA), weather sensors, and CMMS tickets are modeled locally via REST APIs and SQLite for reproducible operation; Terraform configs in `infra/aws/` provision ECS Fargate + API Gateway on demand.

---

## License

MIT — see [LICENSE](LICENSE).
