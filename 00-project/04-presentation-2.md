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

<!-- @layout AA/BC/BC/BC/BC/BC collapse -->

## Main user journeys and requirements

***

### User journey

![User journey from scenario configuration to planning, inspection and retry](https://raw.githubusercontent.com/TFY800/Thesis2026/main/00-project/assets/user-journey.png)

- **Set up:** Choose the drone count, models and formations. If a check fails, show the error and keep the setup so the user can correct it.
- **Plan:** Assign one unique target per drone. Show whether the plan satisfies the motion and separation limits.

***

### Planned interface

![Planned interface with scenario setup on the left, 3D simulation in the centre and results on the right](https://raw.githubusercontent.com/TFY800/Thesis2026/main/00-project/assets/interface-wireframe.png)

- **Inspect:** Play, pause or highlight one drone’s route without replanning.
- **Report:** Verified, failed, incomplete or no plan found.

---

## Initial technical proposal

**C++17** for the planner, **CMake** to build it, and **JSON** to send results to the 3D viewer.

C++ lets the compiler optimize the repeated numeric calculations used to check trajectories.

| Data object | What it holds | Who uses it |
| --- | --- | --- |
| `SimulationSetup` | Drone and target IDs, 3D positions, motion limits, minimum separation | Assignment and trajectory planner |
| `AssignmentResult` | One target and travel time per drone, plus the time lower bound | Trajectory planner |
| `PlanResult` | Run status, verified timed trajectories when available, and timing metrics | 3D viewer |

**Storage:** Export each result as JSON. Add a database if users need to search and compare saved runs.

---

### Module 1 · Simulation setup and input checks

| Data | C++ fields |
| --- | --- |
| `DroneInput` | `id`, `start` (3D), `maxSpeed`, `maxAcceleration` |
| `SimulationSetup` | `drones`, `targets` (IDs and 3D positions), `minSeparation` |

- **Check:** Matching counts, valid positions, positive finite limits, and separation within each formation.
- **Motion rule:** Start and finish at rest. Use the acceleration limit for both speeding up and braking.

```cpp
auto errors = validateSetup(setup);
if (!errors.empty()) return invalidInput(errors);
return planner.plan(setup);
```

---

### Module 2 · Bottleneck Assignment

<!-- @width 84% -->
![At 8.35 seconds, A has only T1. Red lines remove A's row and T1's column, leaving drones B and C with targets T2 and T3.](https://raw.githubusercontent.com/TFY800/Thesis2026/main/00-project/assets/assignment-matrix-reduction.png)

1. **Lower the time limit.** At 8.35 s, the 16.62 s and 9.25 s options are both too slow.
2. **Fix A → T1.** A has only one choice. Remove A’s row and T1’s column from the remaining search.
3. **Minimize the last arrival.** The 2×2 gives B → T2 (6 s) and C → T3 (7 s). Below 7 s, no drone can reach T3. So **7 s is the lower bound before collision checks**.

---

### Module 3 · Slack-based Collision Resolution

**Slack = deadline − travel time.** Start with the **7 s** lower bound as the deadline.

| Drone | Travel time | Slack at 7 s |
| --- | ---: | ---: |
| A | 5 s | **2 s** |
| B | 6 s | **1 s** |
| C | 7 s | **0 s** |

1. **Detect:** A and C get too close between playback frames.
2. **Try:** Delay A within its 2 s slack. C has no room to wait at this deadline.
3. **Verify:** Check separation and motion limits again. If no tested delay passes, report that no verified plan was found within 7 s.

---

### Module 4 · Export a result the viewer can play

| `PlanResult` field | Used for |
| --- | --- |
| `status`, input errors or conflict details | Explain whether the run succeeded and what went wrong. |
| Drone ID, target ID and timed segments | Play verified routes and inspect one drone. |
| `formationTime`, `planningTime` | Show the last arrival time and computation time separately. |

The C++ planner exports the result as JSON. Playback uses the same timed segments that the checker verified.

---

## Semester-2 implementation plan

| Stage | What I will build and test |
| --- | --- |
| 1. Setup and motion | Write the C++ data types and setup checks. Test valid inputs, rejected inputs and arrival at rest. |
| 2. Assignment | Build the 3×3 time matrix. Check the bottleneck solver against all six assignments. |
| 3. Planning and viewer | Detect a conflict between frames, verify a delay candidate and export a result for playback. |
| 4. Scaling | Test 5, 10 and 15 drones. Measure matrix building, matching and trajectory verification separately. |

---

## Open risks and next steps

- Some drone models may lack published acceleration limits. Keep measured or published values separate from simulation assumptions.
- A limited search can stop without finding a verified trajectory. Report that outcome separately from a setup error.
- **Next:** Implement `SimulationSetup`, `validateSetup()` and `travelTime()` in C++ for the three-drone case.
