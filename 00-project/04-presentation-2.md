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

- **Set up:** Check counts, motion settings and safe endpoints. Keep the setup when the user corrects an input or retries.
- **Plan:** Assign one unique target per drone. Show whether the plan satisfies the motion and separation limits.

***

### Planned interface

![Planned interface with scenario setup on the left, 3D simulation in the centre and results on the right](https://raw.githubusercontent.com/TFY800/Thesis2026/main/00-project/assets/interface-wireframe.png)

- **Inspect:** Play, pause or highlight one drone’s route without replanning.
- **Report:** Verified, failed, incomplete or no plan found.

---

## Initial technical proposal

**From a target assignment to a verified simulation plan**

```mermaid
flowchart LR
    S["Simulation setup"] -->|"Positions and limits"| A["Bottleneck assignment"]
    S -->|"Motion and separation limits"| P["Schedule search"]
    A -->|"Targets and lower bound"| P
    P -->|"Timed trajectories"| C["Trajectory checker"]
    C -->|"Pass or conflict report"| P
    P -->|"Verified plan or status"| V["3D viewer"]
```

- **Assignment** chooses where each drone goes. **Scheduling** chooses when each drone moves.
- The checker can send a candidate back for another timing change. The viewer only reads the result.

---

### Why C++ for the planning core?

**C++17 + CMake** for the planner. **JSON** for the result sent to the viewer.

| Design choice | What it changes |
| --- | --- |
| Native loops and a flat `std::vector<double>` | Compile repeated matching operations to machine code. Fill adjacent matrix cells in the inner loop. |
| Reuse travel times and pair checks | Reuse the matrix after a delay. For 15 drones, recheck 14 of 105 pairs if one drone changes. Recheck all pairs if the time interval changes. |
| Profile the same inputs | Compare full rechecks with affected-pair rechecks. Require the same decisions before comparing runtime. |

The expected gains are design choices to test, not measured speedups.

---

### Module 1 · Set up one three-drone case

| Drone | Start (m) | Speed limit | Target | Target position (m) |
| --- | --- | ---: | --- | --- |
| A | (−2, 0, 0) | 1 m/s | T1 | (2, 0, 0) |
| B | (0, 0, 10) | 2 m/s | T2 | (10, 0, 10) |
| C | (0, −4, 0) | 2 m/s | T3 | (0, 8, 0) |

- `SimulationSetup` stores positions, motion limits and **1 m** minimum separation. Target IDs name positions; the solver chooses the mapping.
- Start and end at rest. In this example, A accelerates and brakes at **1 m/s²**; B and C at **2 m/s²**. No response delay.
- For A→T1: **1 s** to accelerate + **3 s** to cruise + **1 s** to brake = **5 s**.

---

<!-- @layout AA/BC/BC/BC/BC/BC collapse -->

### Module 2 · Bottleneck Assignment

***

<!-- @set-gap 0.4 -->

#### Travel times for the same case

| Time (s) | T1 | T2 | T3 |
| --- | ---: | ---: | ---: |
| A | 5.00 | 16.62 | 9.25 |
| B | 6.10 | 6.00 | 7.40 |
| C | 3.24 | 8.35 | 7.00 |

- **6 s:** No drone can reach T3.
- **7 s:** A→T1, B→T2, C→T3. This is the lower bound before separation checks.

***

<!-- @set-gap 0.4 -->

#### Build once, test time limits

```cpp
for (int i = 0; i < n; ++i)
    for (int j = 0; j < n; ++j)
        T[i*n+j] = cost(i,j);
```

<!-- @width 82% -->
```mermaid
flowchart LR
    A["Binary-search time limits"] --> B["Allow pairs within limit"]
    B --> C{"Distinct target for every drone?"}
    C -->|No: raise limit| A
    C -->|Yes: try lower| A
```

---

<!-- @layout AA/BC/BC/BC/BC/BC collapse -->

### Module 3 · Find and verify a timing change

***

<!-- @set-gap 0.4 -->

#### Calculate one useful delay

- A and C cross at **2.5 s**. Checks at **2 s** and **3 s** alone miss it.
- A has **2 s** of slack: **7 s − 5 s**.

<!-- @scale 90% -->
| A’s delay | Closest A–C gap | Result |
| --- | ---: | --- |
| 0 s | 0 m | Fail |
| ≈1.12 s | ≈1.00 m | Boundary |
| **1.20 s** | **1.07 m** | Pass |

**7 s verified: the model’s lower bound.**

***

#### Estimate first, then verify

<!-- @scale 90% -->
- **Estimate:** Use the conflicting motion segments to estimate an unsafe delay window. Try a delay just outside it that fits the available slack.
- **Verify:** Recheck affected pairs over their full trajectories, including waits. Check segment ends and interior distance minima for the **1 m** rule.
- **Fallback:** If no candidate fits, try a later deadline within the search budget. Return only a verified plan, or **No verified plan found**.

---

### Module 4 · Send a result the viewer can play

| `PlanResult` field | Used for |
| --- | --- |
| Drone ID, target ID and departure time | Show the assignment and any waiting time. |
| Timed motion segments | Use the same trajectory for verification and 3D playback. |
| Last arrival, planning duration and status | Show formation time and runtime separately; show a status if verification did not pass. |

The viewer loads the JSON once. Playing the result or selecting a drone does not run the planner again.

---

### Test correctness, then measure speed

| Test | Acceptance check |
| --- | --- |
| Three-drone end-to-end case | Check all 6 assignments, the between-frame conflict, the 1.20 s delay and the 7 s final arrival. |
| Delay estimates vs. 0.5 s grid | Compare verified results, number of candidates checked and runtime under the same limit. |
| 5, 10 and 15 drones | Use the same machine and build. Check that full and affected-pair checks agree on the same candidates before timing. |

**Report separately:** Median planner runtime, formation time in successful runs, and the rate of verified plans.

---

## Semester-2 implementation plan

| Stage | Planned work and checkpoint |
| --- | --- |
| 1. Scenario and motion model | Define formations, ground starts, per-drone motion settings and travel times. Implement bottleneck assignment. |
| 2. Verification and baseline planner | Check safe and unsafe cases. Use conflict windows to suggest departure delays and compare with a fixed delay grid. |
| 3. Local optimization and 3D viewer | Add conflict counts, slack and adjustable neighborhoods. Connect verified trajectories to playback. |
| 4. Experiments and refinement | Test several swarm sizes and conflict patterns. Measure formation time and planning time separately. Refine the interface and documentation. |

First-person viewing is a later extension after the core planner and viewer.

---

## Open risks and next steps

<!-- @scale 90% -->
| Risk or open choice | Next step |
| --- | --- |
| Model data may omit acceleration or response behaviour | Separate sourced values from explicit simulation assumptions. |
| The delay search may run out of checks | Limit the three-drone case to its first candidate. Verify that it reports no verified plan without claiming that none exists. |
| Numerical checks may miss violations | Test between-frame cases and define conservative verification tolerances. |
| Ground layout, supported formations and scale remain open | Define representative scenarios and input limits. Test increasing swarm sizes. |
| 3D viewer platform and framework remain open | Test JSON export and playback with a small scenario before choosing the viewer framework. |

Next: finalize the motion model and define benchmark cases.
