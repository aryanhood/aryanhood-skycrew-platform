# SkyCrew Platform

An AI system that plans drone missions from plain English, checks them against safety rules, asks a person to approve, and flies them.

![SkyCrew mission demo](https://raw.githubusercontent.com/aryanhood/skycrew/main/docs/demo.gif)

## Dashboard

![Dynamic Envelope dashboard](https://raw.githubusercontent.com/aryanhood/droneoperations-agent/e9177e7/assets/screenshots/02_dynamic_envelope_map.png)

## How the three parts work together

The platform joins three separate tools into one system. SkyCrew is the brain: it reads safety rules, plans the route, asks a person before any risky flight, and flies the simulator. Dynamic Envelope (`droneoperations-agent`) is the reflexes: while the drone is in the air, it keeps a moving safety box around the drone and watches for obstacles. AerialVLM (`aerial-vlm`) is the eyes: it reads camera photos and counts people, vehicles and two-wheelers in strict JSON.

```mermaid
flowchart LR
  Op["Operator"] --> Plan["SkyCrew Planner"]
  Plan --> Pin["Pinecone (SOPs and Memory)"]
  Pin --> Plan
  Plan --> Safe["SkyCrew Safety Rules"]
  Safe --> Hitl["Human Approval"]
  Hitl --> Exec["SkyCrew Flight Executor"]
  Exec --> Px4["PX4 Simulator"]
  Px4 --> Exec
  Exec --> Daa["droneoperations-agent (Obstacle Avoidance)"]
  Daa --> Exec
  Exec --> Vis["SkyCrew Vision Step"]
  Vis --> Vlm["aerial-vlm (Vision Model)"]
  Vlm --> Vis
  Vis --> Pin
  Plan --> Ls["LangSmith"]
  Exec --> Ls
```

## Repositories

| Repository | What it does | Measured result |
|---|---|---|
| [aryanhood/skycrew](https://github.com/aryanhood/skycrew) | Plans missions from safety procedures, enforces fixed flight rules, waits for human approval, and flies PX4. | 85.28 m flight on AWS PX4, 96.0% on 100 safety procedure questions |
| [aryanhood/aerial-vlm](https://github.com/aryanhood/aerial-vlm) | Fine-tuned vision model that reads a drone photo and returns strict JSON counts of people, vehicles and two-wheelers. | 100.00% valid JSON across 36 VisDrone images (40.03 total MAE) |
| [aryanhood/droneoperations-agent](https://github.com/aryanhood/droneoperations-agent) | Keeps a moving 40 m safety box around the drone, predicts collisions, and picks safe avoidance moves. | 100 evaluations in under 0.5 s, 5 of 5 tests pass |

## How a mission runs

1. An operator writes a plain English mission request.
2. The Planner searches 65 aviation safety procedures in Pinecone and proposes waypoints.
3. Fixed Python rules check altitude, geofence, no-fly zones, battery and wind, and pause risky flights for a yes or no from a person.
4. The Executor flies the approved route in the PX4 simulator while checking live obstacle tracks through the obstacle avoidance module, holding or returning home if a hazard appears.
5. The Vision step inspects aerial frames through Gemini or `aerial-vlm`, saves the summary to Pinecone, and logs the full run in LangSmith.

## Built with

Python 3.12, LangGraph, Gemini, Qwen2-VL-2B, PyTorch, Pinecone, LangSmith, MAVSDK, PX4, FastAPI, Pydantic, Docker, Terraform, AWS ECS Fargate.

Author: Aryan Hood | [LinkedIn](https://www.linkedin.com/in/aryanhood/)
