# VLEO-DIGITALTWIN

A digital twin of a **very-low-Earth-orbit (VLEO) satellite** that lets a team test the satellite's missions on the ground before it ever flies. A MATLAB/Simulink simulation computes orbit and attitude, a Python WebSocket relay carries data in both directions, and a CesiumJS front end draws the satellite and lets you fly it.

Team project · 2026 · OCTOLAB (Korea Aerospace University) × LIG D&A
My part: the CesiumJS front end (14 JavaScript modules).

> **This repository shows structure only.**
> Because this is a team project, the contents of every file (code, models, data, 3D assets) have been intentionally left out. Only the folder and file layout is published, so each file is a one-line placeholder.
> Footage of the system in action is on my portfolio: [portfolio](https://yumin-jeon.github.io).

## Highlights

- The satellite orbits at 300 km and runs 11 control modes.
- It can track 17 virtual targets: 10 ships, 6 aircraft and the Nuri launch vehicle.
- Clicking a target in the browser becomes a tracking command; the UI flips to **LOCKED** when the pointing error drops below 1°.
- In verification runs, the inertial (ECI), nadir and safe modes held roughly 0.01° of control error.
- Recognition: Hanwha Aerospace CEO Award · 1st prize, ICT Convergence Project Competition · 1st prize, AI Convergence Capstone Design R&D Project.

## Why very low orbit

At roughly 250–450 km, the same optics give sharper ground resolution, communication delay drops and launch costs fall. The catch is that residual atmosphere adds drag and disturbance torque, and real hardware is hard to test on the ground. A digital twin closes that gap.

## Architecture: three parts, one loop

```
┌─────────────────────────┐   files    ┌──────────────────┐  WebSocket  ┌───────────────────────┐
│ Simulation              │ ─────────▶ │ Relay (Python)   │ ──────────▶ │ Front end (CesiumJS)  │
│ MATLAB / Simulink       │            │ watches + routes │             │ 3D view, monitors, UI │
│ orbit, attitude, flight │ ◀───────── │ both directions  │ ◀────────── │ sends every command   │
│ software, actuators     │  commands  └──────────────────┘   commands  └───────────────────────┘
└─────────────────────────┘
```

**Simulation (MATLAB/Simulink).** Environment, flight software, actuators, and orbit and attitude dynamics. Disturbances come from the Sentman gas–surface interaction model, the NRLMSISE-00 atmosphere, EGM2008 gravity and the WMM2025 magnetic field. Reaction wheels, magnetorquers and a thruster carry out the commands.

**Relay (Python).** Telemetry, target trajectories and user commands travel on three separate channels. The relay reconnects automatically, warns when telemetry goes stale, and automatically checks time order, valid values and motion limits before anything reaches the screen.

**Front end (CesiumJS).** Draws the satellite and its targets in 3D and sends every command back to the simulation. Details below.

## What the front end does

**Live 3D view.** The satellite model with body axes, velocity, nadir and north/south indicators, an orbit trail and a sun line. Four cameras: tracking, satellite wide, satellite zoom, and a ground-sample-distance view with a scale bar.

**Target layer.** Ships, aircraft and the Nuri rocket, each with its own 3D model and heading line. Roughly 185,000 time-series samples are rendered live. Orientation is derived from each target's velocity, old samples are pruned, and the layer resets cleanly when the simulation restarts.

**Smooth playback.** Telemetry arrives once a second. The front end interpolates between packets, follows the simulation's clock speed and keeps the Cesium clock in sync, so motion stays smooth at any playback rate.

**Mission Monitor window.** A separate, resizable window with several panels:
- *Ground track map* in the style of Gpredict: ground track, coverage footprint, a predicted future track, day/night shading from the sun position, a polar view and the next ground-station pass with a countdown.
- *Mission event timeline*: ground-station passes, passes over the region of interest and eclipses, with a list of upcoming events.
- *Power panel*: battery state of charge, charge/discharge, and power consumption versus generation.
- *Disturbance graphs*: force and torque broken down by cause (for example drag, solar radiation pressure, gravity gradient).
- *LVLH attitude 3D view*: the satellite's attitude relative to its orbital frame, drawn with three.js.
- *Reaction wheel monitor*: wheel speeds and torques at a glance.

**Rule Commander.** Write rules such as "if this value holds for N seconds, switch to this mode". The browser sends the rules to the rule engine and shows what the engine reports back, so the browser and MATLAB windows never disagree.

**Joystick, keyboard and graphs.** Fly the satellite with a flight joystick through the Gamepad API, or with the keyboard. Stick deflection sets a target body rate. Six live graphs compare commanded and actual angular rate and attitude.

**Visual effects.** Sensor-style views such as a swath view that fits the field of view to the altitude.

## Target tracking

In target-tracking mode the front end draws a bounding box around the chosen target, and the box color shows the state:

| State | Meaning |
|---|---|
| SELECTED | The target is clicked and gets a red bounding box |
| TRACKING | The satellite slews toward it and the box turns orange |
| LOCKED | Pointing error is under 1° |

## Control modes

Nine modes are available in the UI: no control, rate damping, inertial pointing, nadir pointing, interactive, sun pointing, headless, target pointing and target tracking. The simulation adds orbit recovery and automatic momentum dumping.

## Interface between simulation and front end

- Simulink writes telemetry (satellite state, attitude, wheel data, sun position and more) and target samples about once per simulated second.
- The browser sends mode changes, angular-rate commands and target selections; the simulation reads and clears them on a fixed command period.
- All file and JSON handling lives in a few dedicated MATLAB functions, because the Simulink function blocks that generate code cannot do file I/O themselves.

## Repository structure

```
VLEO-DIGITALTWIN/
├─ vleo_attitude_simulink/
│  └─ Source/
│     ├─ etc/          # simulation ↔ front end input/output functions
│     └─ rules/        # rule-based mode switching
└─ digital-twin-front-end/
   ├─ run_simV1.bat    # one-click launcher
   ├─ main/
   │  ├─ websocket_relay.py     # relay server
   │  └─ html_refactoring/      # web front end
   │     ├─ index.html, css/
   │     └─ js/                 # 3D scene, monitors, controls, rule UI, joystick ...
   ├─ src/target/      # target data handling
   └─ data/            # runtime data, target generator
```

## Tech stack

| Area | Tools |
|---|---|
| Simulation | MATLAB, Simulink |
| Relay | Python, WebSocket |
| Front end | CesiumJS, JavaScript, Chart.js, three.js |
