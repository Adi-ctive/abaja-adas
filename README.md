# aBAJA Autonomous Vehicle — Level 2 ADAS

Perception, control and validation for an autonomous off-road vehicle built for
**aBAJA SAEINDIA**, Team **AAcroracerZ** (team ID 264001), Acropolis Institute of
Technology and Research.

**aBAJA 2026 result: 3rd place overall.**
1st in Autonomous Emergency Braking · 3rd in Lane Keep Assist · 2nd in Software
Design · 3rd in Hardware Design · 1st in the Business Event.

**aBAJA 2025:** Winner of the Drive-by-Wire Award, plus a Special Token of
Appreciation from the aBAJA Technical Team, given to our team alone.

---

## About this repository

> **The source code is confidential and is not published here.**
> It is competition work owned jointly with my team and it stays private.
>
> This is a public showcase built from the recorded runs and results, so the
> engineering and the reasoning can be looked at without exposing the
> implementation. Everything in `results/` was extracted from my own ROS2 bag
> recordings of real runs.

---

## The system

A Level 2 ADAS stack running on an embedded GPU platform over ROS2, actuating a
real vehicle over CAN.

| Layer | What it does |
|---|---|
| Perception | Camera lane detection and object detection, 77 GHz automotive radar over CAN, ground-plane and intrinsic camera calibration |
| Fusion | Radar for range, camera for identity, associated per angular zone, Kalman filtered with covariance set from measured sensor noise |
| Functions | AEB, ACC, Lane Keep Assist, Traffic Sign and Light Detection, endurance mode |
| Arbitration | One safety layer above the functions. Every fault resolves to one of two actions: stop, or hand control back to the driver |
| Actuation | Brake, steering and throttle over CAN, with simultaneous throttle-and-brake blocked at the bus boundary |
| Simulation | IPG CarMaker over the Raw Signal Interface, so perception runs on real image data rather than ground-truth object lists. BeamNG.tech as a second environment |

---

## Recorded runs

`results/plots/` and `results/data/` are generated from my own ROS2 bags of
recorded runs. Each bag carries vehicle speed, radar track lists, road ground
truth and inertial data.

### AEB

![AEB speed across all runs](results/plots/aeb_all_runs.png)

Five recorded AEB runs. The vehicle accelerates to roughly 33 km/h, holds
cruise, then brakes for the target.

| Run | Duration | Peak speed | Nearest radar target at stop |
|---|---|---|---|
| aeb1 | 20.9 s | 32.9 km/h | 5.33 m |
| aeb2 | 35.2 s | 33.2 km/h | 5.71 m |
| aeb3 | 20.9 s | 33.0 km/h | — |
| aeb4 | 34.3 s | 33.2 km/h | 4.55 m |
| aeb5 | 19.5 s | 33.3 km/h | 7.79 m |

The event requirement was to stop within a band around a 6 m target, scored on
position rather than on simply avoiding contact. That distinction drove the whole
design: in ordinary collision avoidance overbraking is free, but when the
stopping *position* is scored, braking too hard is a penalty. The final approach
was a speed-scheduled feedforward brake map built from a calibration sweep,
rather than closed-loop feedback on a deceleration signal that only settled after
the stop was already over.

### ACC

Five recorded ACC runs, following a lead vehicle and closing to a gap.

| Run | Duration | Peak speed | Closest approach |
|---|---|---|---|
| acc1 | 32.3 s | 22.6 km/h | 2.61 m |
| acc2 | 32.0 s | 32.2 km/h | 1.63 m |
| acc3 | 23.8 s | 33.3 km/h | 2.09 m |
| acc4 | 35.4 s | 32.5 km/h | 1.89 m |
| acc5 | 39.7 s | 32.6 km/h | 5.91 m |

Per-run plots for all ten runs are in [`results/plots/`](results/plots/).


---

## The system running

**AEB panel — BEV radar and camera, side by side.** Left is the bird's-eye view
built from radar tracks fused with camera detections. Right is the forward camera
with ego speed and the current threat state. This is the view used to debug the
whole stack.

![AEB panel](results/media/aeb_panel.gif)

| Forward camera during an AEB event | Oval track, point of view |
|---|---|
| ![camera](results/media/aeb_camera_view.gif) | ![oval](results/media/oval_track_pov.gif) |

---

## Per-run analysis

Every run produces the same plot set automatically, so runs are comparable
rather than described.

| | |
|---|---|
| ![speed and brake](results/plots/aebrun_SpeedBrake.png) | ![deceleration profile](results/plots/aebrun_DecelProfile.png) |
| Speed against brake command | Deceleration profile through the stop |
| ![bird's eye](results/plots/aebrun_BEV.png) | ![distance](results/plots/aebrun_DistTime.png) |
| Bird's-eye trajectory with the target | Range to target over time |

## Brake calibration

The feedforward brake map was not tuned by hand. A sweep was run across brake
values at each speed, the steady deceleration was measured for each, and the
resulting curve was inverted into a lookup.

| | |
|---|---|
| ![calibration iterations](results/plots/calib_iterations.png) | ![deceleration curve](results/plots/calib_decel_curve.png) |
| Every calibration iteration | Fitted deceleration against brake value |

![brake trend](results/plots/calib_brake_trend.png)

---

## Validation

Validation was treated as its own engineering problem rather than a demo.

**Scenario suites.** Scenarios were derived from the safety analysis rather than
invented, and grouped by what they were testing: target scenarios (`T-STA`,
`T-CUT`, `T-MUL`, `T-CRS`, `T-LED`, `T-FPV`), ODD scenarios (`O-ENV`, `O-SUR`,
`O-MUL`) and lane scenarios including deliberate out-of-ODD cases (`L-CFG`,
`L-WID`, `L-OOD-SPD`, `L-OOD-WID`). Over 1,000 runs were executed across AEB and
lane keeping.

**Standard test cases.** The suite includes Euro NCAP style car-to-car cases —
CCRs (stationary), CCRm (moving) and CCRb (braking) — run at defined speeds and
deceleration levels, so results are comparable to something outside the
competition.

**Fault injection.** 21 faults were injected across the perception, estimation,
control and bus layers, each on top of a real base scenario:

| Layer | Faults injected |
|---|---|
| Sensing | radar lag, dropped tracks, stale sync, cold-start noise |
| Estimation | GNSS drift, GNSS jump, IMU bias, heading bias, stale velocity high and low |
| Control | gain zero, gain low, gain high, tick stall, cruise race condition |
| Zones | zone clear, zone flap |
| Bus | CAN garble, command outage, command freeze, repeated outage |

**Result: 21 of 21 ended in a safe stop. Zero failures.** That is the point of
the arbitration layer — a fault anywhere upstream still resolves to a defined
terminal state rather than undefined behaviour.

---

## Safety analysis

The safety case was built before the validation suite, and the suite was derived
from it.

ODD definition, then HARA, then unsafe control actions, then loss scenarios,
following STPA. Scope deliberately extended past camera and radar to GNSS, IMU,
the compute platform, the CAN bus and the ROS2 interface, because a bus dropout
or a thermal throttle is a hazard source like any other.

The decision that made it durable: the analysis was written against the module
**interface** — cross-track error and heading — rather than against the
implementation. The lateral controller was later swapped and the analysis
survived without being redone.

---

## Team and scope

Built with Team AAcroracerZ across two competition seasons. The vehicle was a
team effort across mechanical, electrical and software. My work was the ADAS
software: perception, the control functions, sensor integration, the simulation
and validation pipeline, and the safety analysis, and I was head of the safety
team for the 2026 season.

Nothing here should be read as a claim over the whole vehicle.
