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

**C++17 + CMake** for the planning program. **JSON** for the data sent to the 3D viewer.

| Module | What the program does | Output |
| --- | --- | --- |
| Setup | Read and validate positions and motion limits. | Validated setup or input errors |
| Assignment | Build a travel-time matrix and assign distinct targets. | Target IDs and a time lower bound |
| Planning and checks | Build timed trajectories and check the result. | Verified trajectories or a status |
| Viewer | Load the result and play it back. | 3D playback and drone details |

C++ compiles the repeated matching and separation checks to native code. These checks run across many drone pairs and candidate plans. Measure their runtime as the drone count grows.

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

<!-- @layout AA/BC/BC/BC/BC/BC collapse -->

### Module 2 · Build the time matrix and assign targets

***

#### Three drones, three targets

| Time (s) | T1 | T2 | T3 |
| --- | ---: | ---: | ---: |
| A | 5.00 | 16.62 | 9.25 |
| B | 6.10 | 6.00 | 7.40 |
| C | 3.24 | 8.35 | 7.00 |

At **6 s**, nobody can reach T3. At **7 s**, A→T1, B→T2 and C→T3 form a valid match. **7 s is the lower bound before collision checks.**

***

#### Implement in C++

```cpp
for (int i = 0; i < n; ++i)
    for (int j = 0; j < n; ++j)
        T[i*n+j] = cost(i,j);
```

- `cost()` uses 3D distance and motion limits, including braking to rest.
- Reuse the flat matrix to test which time limit allows a complete matching.

---

### Module 3 · Build and check the movement

| Function | What it does |
| --- | --- |
| `buildTrajectories()` | Produce timed segments from the assignment and departure times. |
| `verifyTrajectories()` | Check speed and acceleration limits, arrival at rest, and separation throughout the movement. |
| `tryDepartureDelay()` | If two drones conflict, try delaying a departure and check the new candidate. |

**First test:** A and C come too close between playback frames. The checker must report that conflict. A is due to arrive at 5 s, so up to 2 s of delay can fit within the 7 s lower bound. Verify the adjusted trajectories before showing success.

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
