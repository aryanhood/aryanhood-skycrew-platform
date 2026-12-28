# SkyCrew

Autonomous drone-in-a-box operations for industrial sites. One operator runs a fleet of docked drones for inspection and security.

![SkyCrew live operations](assets/map_bhadla_solar_grid.png)

## Problem

Solar parks, refineries and ports need daily inspection. Manual drone flights are slow, need a pilot on site, and are hard to audit.

## Product

| Module | Repository | Role |
|---|---|---|
| Operator Console | [skycrew-ai](https://github.com/aryanhood/skycrew-ai) (private) | Map UI, dispatch, compliance |
| Flight Engine | [skycrew](https://github.com/aryanhood/skycrew) | Plan, safety check, fly |
| Collision Avoidance | [drone-agent](https://github.com/aryanhood/drone-agent) | Real-time obstacle avoidance |
| Vision Triage | [aerial-vlm](https://github.com/aryanhood/aerial-vlm) | Images to incidents and work orders |

## Demo

<p>
  <img src="assets/map_daa_zoom.png" width="49%" alt="Obstacle avoidance" />
  <img src="assets/map_divert_dock_first.png" width="49%" alt="Emergency diversion" />
</p>

<p>
  <img src="assets/map_admin_compliance.png" width="49%" alt="Compliance and logbook" />
  <img src="https://raw.githubusercontent.com/aryanhood/skycrew/main/docs/demo.gif" width="49%" alt="PX4 flight" />
</p>

## Key Outcomes

- Mission from plain English or one click, with safety checks before arming
- Auto-avoids aircraft and diverts to a healthy dock on failure
- Inspection images become prioritized work orders
- Full audit trail for regulators (DGCA / FAA / EASA)

Simulation only (PX4 SITL). Not flown on physical hardware.

**License:** [MIT](LICENSE)
