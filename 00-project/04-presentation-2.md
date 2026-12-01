---
title: "Drone Swarm Formation Changes — Presentation 2"
text-scale: 75%
table-scale: 90%
project_outline: "[[00-project/01-project-outline]]"
---

# Investigation of Optimal Path Planning and Formation Changes in Drone Swarms

Presentation 2

Author: Tao Fuyuan  
Neptun: GF9EDC  
Supervisor: Professor Oláh Gábor  
Project ID: 2026-OG-03

---

## Specification summary

- A 3D simulator for planning and inspecting drone formation changes.
- Users: drone show planners and students comparing planning methods.
- Users choose the drone count, drone models, initial state and target formation.
- The main objective is to reduce the time until the last drone arrives, while satisfying motion and separation limits.

---

## Main user journeys and requirements

<!-- @width 90% -->
![User journey from scenario configuration to planning, inspection and retry](https://raw.githubusercontent.com/TFY800/Thesis2026/main/00-project/assets/user-journey.png)

- Keep the current setup when the user corrects an input or retries planning.
- Selecting a drone changes the route highlight without running the planner again.

---

### Main requirements

| Requirement | Acceptance criterion |
| --- | --- |
| Configure the scenario | The drone count matches the number of initial and target positions. Each drone has a motion profile. |
| Validate inputs | Invalid counts, missing parameters or unsafe endpoints produce a clear message before planning. |
| Plan and verify | Every drone has one unique target. Successful trajectories satisfy the configured limits. |
| Inspect the result | Users can play or pause the simulation and highlight one drone's route. |
| Report the outcome | Show verified success, violations, incomplete checks or no verified plan within the search budget. |

---

### Planned interface

<!-- @width 85% -->
![Planned interface with scenario setup on the left, 3D simulation in the centre and results on the right](https://raw.githubusercontent.com/TFY800/Thesis2026/main/00-project/assets/interface-wireframe.png)

*Static wireframe. Drone models, formations and the route are illustrative placeholders.*

---

## Initial technical proposal

<!-- @width 90% -->
![Proposed system structure connecting configuration, the planning core, independent verification, the 3D viewer and result metrics](https://raw.githubusercontent.com/TFY800/Thesis2026/main/00-project/assets/technical-overview.png)

- Separate the planner, trajectory checker and 3D viewer.
- Exchange the same scenario, time-based trajectories and verification report between modules.

---

### Travel time and target assignment

<!-- @width 90% -->
![Travel-time cost matrix with a Hungarian baseline and bottleneck assignment](https://raw.githubusercontent.com/TFY800/Thesis2026/main/00-project/assets/time-assignment.png)

- Calculate single-drone travel times using the chosen speed, acceleration, braking and response-delay model.
- Compare greedy and Hungarian baselines with bottleneck assignment. Compute the lower bound L from valid single-drone minimum-time costs, ignoring mutual collisions.

---

### Conflict count, time slack and local scope

<!-- @width 80% -->
![Conflict relationships, a nearby initially safe drone and time slack in a fixed-assignment example](https://raw.githubusercontent.com/TFY800/Thesis2026/main/00-project/assets/conflicts-slack-scope.png)

- Count distinct conflicting partners and estimate the cost of changing each drone.
- Use time slack to identify adjustments that may avoid extending the formation completion time.
- Include nearby trajectories in the relevant time window. Recompute conflicts and slack after changes.

---

## Semester-2 implementation plan

| Stage | Planned work and checkpoint |
| --- | --- |
| 1. Scenario and motion model | Define formations, ground starts, per-drone parameters and single-drone travel times. Implement assignment baselines. |
| 2. Verification and baseline planner | Check known safe and unsafe cases. Produce a first verified formation change using simple timing adjustments. |
| 3. Local optimization and 3D viewer | Add conflict counts, slack and adjustable neighborhoods. Connect verified trajectories to playback. |
| 4. Experiments and refinement | Compare methods on the same scenarios. Measure completion time, planning time and verification outcomes. Refine the interface and documentation. |

First-person viewing is a later extension after the core planner and viewer.

---

## Open risks and next steps

<!-- @scale 90% -->
| Risk or open choice | Next step |
| --- | --- |
| Model data may omit acceleration or response behaviour | Separate sourced values from explicit simulation assumptions. |
| Timing adjustments may not resolve all conflicts within the available slack | Test small scenarios with different conflict patterns. |
| Numerical checks may miss violations | Test between-frame cases and define conservative verification tolerances. |
| Ground layout, supported formations and scale remain open | Define representative scenarios and input limits. Test increasing swarm sizes. |
| Implementation platform and 3D framework remain open | Run a small feasibility test before choosing the stack. |

Next: finalize the motion model and define comparison cases.
