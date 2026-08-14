<div align="center">

# Aegis Swarm Operations Platform

### Real-Time Multi-UAV Simulation and Mission-Control Environment for Fault-Tolerant Swarm Coordination

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=white" alt="React 19">
  <img src="https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Vite-6-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Three.js-3D%20Simulation-black?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React%20Three%20Fiber-3D%20Visualization-000000?style=for-the-badge" alt="React Three Fiber">
  <img src="https://img.shields.io/badge/MapLibre%20GL-Tactical%20Mapping-396CB2?style=for-the-badge" alt="MapLibre GL">
  <img src="https://img.shields.io/badge/Google%20Gemini-AI%20Copilot-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Google Gemini">
  <img src="https://img.shields.io/badge/MAVLink-Mission%20Bridge-orange?style=for-the-badge" alt="MAVLink">
</p>

<br>

<p align="center">
  <a href="https://ai.studio/apps/drive/1j5D_UVH5lOHMvmKhCvZNV8YyeQrvNBrJ">
    <img src="https://img.shields.io/badge/%E2%96%B6%20INTERACTIVE%20SIMULATION-OPEN%20IN%20AI%20STUDIO-00A86B?style=for-the-badge" alt="Open Interactive Simulation">
  </a>
  <a href="https://github.com/ShazinHijazy/final-year-project">
    <img src="https://img.shields.io/badge/SOURCE%20CODE-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Source Code">
  </a>
</p>

<br>

<p align="center">
  <a href="https://scholar.google.com/citations?user=gjZ9LDQAAAAJ&hl=en">
    <img src="https://img.shields.io/badge/Google%20Scholar-Research%20Profile-4285F4?style=for-the-badge&logo=google-scholar&logoColor=white" alt="Google Scholar">
  </a>
  <a href="https://independent.academia.edu/MohamedHijazyShazinHassan">
    <img src="https://img.shields.io/badge/Academia.edu-Research%20Profile-41454A?style=for-the-badge" alt="Academia.edu">
  </a>
  <a href="https://orcid.org/0009-0009-9256-7824">
    <img src="https://img.shields.io/badge/ORCID-0009--0009--9256--7824-A6CE39?style=for-the-badge&logo=orcid&logoColor=white" alt="ORCID">
  </a>
</p>

<br>

<p align="center">
  <a href="#overview">Overview</a>
  •
  <a href="#interactive-simulation">Simulation</a>
  •
  <a href="#system-architecture">Architecture</a>
  •
  <a href="#swarm-coordination">Swarm Coordination</a>
  •
  <a href="#getting-started">Getting Started</a>
  •
  <a href="#research-context">Research Context</a>
</p>

</div>

---

## Overview

**Aegis Swarm Operations Platform** is a browser-based multi-UAV simulation and mission-control environment developed to study swarm coordination, autonomous mission execution, dynamic leader selection and fault-tolerant multi-agent behaviour.

The system models a virtual fleet of **12 UAVs** and continuously updates their simulated state through a real-time simulation loop. The platform combines a 3D tactical environment, mission planning, telemetry, swarm coordination, leader selection, environmental conditions, battery behaviour, geographic visualization and an AI-assisted operations interface.

The project is designed as a software research and engineering platform through which multi-UAV coordination concepts can be observed, tested and progressively extended toward more advanced simulation, hardware-in-the-loop and physical UAV integration.

---

# Interactive Simulation

<div align="center">

## ▶ Explore the Simulation

<a href="https://ai.studio/apps/drive/1j5D_UVH5lOHMvmKhCvZNV8YyeQrvNBrJ">

<img src="https://img.shields.io/badge/LAUNCH%20INTERACTIVE%20SIMULATION-%E2%96%B6%20OPEN%20AI%20STUDIO-00A86B?style=for-the-badge" alt="Launch Interactive Simulation">

</a>

<br><br>

**The repository contains an actual real-time software simulation, not only a static dashboard.**

</div>

The simulation is implemented in the application core and continuously updates the state of the virtual fleet. The current implementation initializes **12 virtual UAVs**, maintains a simulation clock and updates the fleet at a configured **60 Hz tick rate**.

The existing repository also provides an AI Studio application link for opening the application interactively.

### What the simulation includes

<div align="center">

|       Simulation Capability       |    Status   |
| :-------------------------------: | :---------: |
|          12 Virtual UAVs          |      ✅      |
|     Real-Time Simulation Loop     |      ✅      |
|            UAV Position           |      ✅      |
|              Velocity             |      ✅      |
|            Acceleration           |      ✅      |
|              Takeoff              |      ✅      |
|              Landing              |      ✅      |
|         Mission Waypoints         |      ✅      |
|     Swarm Formation Behaviour     |      ✅      |
|      Dynamic Leader Selection     |      ✅      |
|       UAV Fitness Evaluation      |      ✅      |
|         Battery Behaviour         |      ✅      |
| Communication/RSSI Representation |      ✅      |
|        Environmental State        |      ✅      |
|        Flight-Path History        |      ✅      |
|          3D Visualization         |      ✅      |
|      Tactical Geographic Map      |      ✅      |
|       AI Operations Copilot       |      ✅      |
|     Live Physical UAV Control     |      ❌      |
|        Hardware-in-the-Loop       |      ❌      |
|      Live MAVLink Connection      |      ❌      |
|     ROS 2 Hardware Integration    | Future Work |

</div>

> **Simulation scope:** Aegis currently provides a software-based UAV swarm simulation. It should not be interpreted as a flight-certified simulator, a high-fidelity aerodynamic simulator or a physical UAV control system.

---

# Motivation

Multi-UAV systems introduce coordination challenges that become increasingly difficult as the number of autonomous agents increases.

A centralized architecture can create dependencies on a single controller or leader. Distributed architectures can improve resilience, but require mechanisms for maintaining coordination when vehicle health, communication quality, battery state or mission conditions change.

Aegis explores these challenges through a controllable virtual environment.

Each UAV maintains its own simulated operational state while participating in the wider swarm. This allows the system to investigate:

* multi-agent coordination
* leader selection
* mission execution
* formation behaviour
* inter-UAV separation
* battery-aware decision making
* communication quality
* environmental conditions
* fault and failover concepts
* human interaction with autonomous systems

---

# Project Objectives

<div align="center">

<table>
<tr>
<th>Objective</th>
<th>Description</th>
</tr>

<tr>
<td>Multi-UAV Simulation</td>
<td>Model and visualize a virtual fleet of autonomous UAVs operating within a shared environment.</td>
</tr>

<tr>
<td>Swarm Coordination</td>
<td>Provide mechanisms for coordinating multiple UAVs using selectable swarm behaviour models.</td>
</tr>

<tr>
<td>Dynamic Leadership</td>
<td>Evaluate UAV state and use a composite fitness score to support leader selection.</td>
</tr>

<tr>
<td>Mission Execution</td>
<td>Plan, upload and execute waypoint-based missions.</td>
</tr>

<tr>
<td>Fault-Tolerant Architecture</td>
<td>Provide a framework for investigating leader failure and replacement concepts.</td>
</tr>

<tr>
<td>Telemetry Modelling</td>
<td>Represent position, motion, battery, communication and sensor information for each UAV.</td>
</tr>

<tr>
<td>Visualization</td>
<td>Provide 3D and geographic representations of swarm behaviour.</td>
</tr>

<tr>
<td>AI-Assisted Analysis</td>
<td>Provide an operations copilot capable of analysing the current swarm state.</td>
</tr>

</table>

</div>

---

# System Architecture

Aegis is structured around a simulation core surrounded by mission-control, visualization and service layers.

<div align="center">

```mermaid
flowchart TB

    OP["Operator"]

    subgraph UI["Mission Control Interface"]
        DASH["3D Flight Dashboard"]
        PILOT["Pilot / Mission View"]
        MAP["Tactical Map"]
        PLAN["Architecture / Planning"]
        LOGS["System Logs"]
        COPILOT["AI Operations Copilot"]
    end

    subgraph SIM["Simulation Core"]
        STATE["Swarm State"]
        TICK["60 Hz Simulation Loop"]
        SCORE["UAV Fitness Evaluation"]
        LEADER["Leader Selection"]
        MOTION["Motion Model"]
        MISSION["Mission Manager"]
        ENV["Environment Model"]
    end

    subgraph SERVICES["Services"]
        GEMINI["Gemini Service"]
        BRIDGE["Hardware Bridge"]
    end

    subgraph EXT["External Integration"]
        API["Google Gemini API"]
        MAV["MAVLink-Oriented Interface"]
        FUTURE["Future ROS 2 / Hardware"]
    end

    OP --> UI

    DASH --> STATE
    PILOT --> MISSION
    MAP --> MISSION
    PLAN --> STATE
    LOGS --> STATE
    COPILOT --> GEMINI

    STATE --> TICK
    TICK --> SCORE
    SCORE --> LEADER
    LEADER --> MOTION
    MISSION --> MOTION
    ENV --> MOTION
    MOTION --> STATE

    GEMINI --> API
    BRIDGE -. planned integration .-> MAV
    BRIDGE -. future integration .-> FUTURE

    STATE --> GEMINI
    STATE --> BRIDGE
```

</div>

---

# Simulation Model

## Simulation Rate

The current simulation is configured to operate at:


$$f_{sim}=60\ Hz$$

with:


$$\Delta t=\frac{1}{60}$$

seconds per simulation tick.

The application creates an interval using the configured tick rate and executes `runTelemetryTick()` continuously.

---

## Virtual UAV Fleet

The initial swarm contains **12 virtual UAVs**.

The UAVs are initially arranged in a 4-column grid and assigned across three virtual squadrons:

* ALPHA
* BRAVO
* CHARLIE

The initial virtual UAV model contains position, velocity, acceleration, orientation, target state, mission path, sensor information, battery state, RSSI, latency, fitness score and historical path information.

<div align="center">

| UAV State Category | Simulated Parameters                            |
| :----------------: | :---------------------------------------------- |
|      Identity      | ID, Callsign, Squadron                          |
|  Operational State | Standby, Armed, Flying                          |
|     Flight Mode    | Stabilized, Takeoff, Land, Mission, Position    |
|      Position      | X, Y, Z                                         |
|       Motion       | Velocity, Acceleration                          |
|     Orientation    | Pitch, Roll, Yaw                                |
|       Mission      | Target, Waypoint Path                           |
|         IMU        | Acceleration, Gyroscope, Drift                  |
|        LiDAR       | Points, Maximum Range, Noise Floor              |
|        GNSS        | Latitude, Longitude, Altitude, HDOP, Satellites |
|       Battery      | Voltage, Current, Percentage, Sag               |
|    Communication   | RSSI, Latency                                   |
|    Coordination    | Leader State, Fitness Score                     |
|       History      | Recent Flight Path                              |

</div>

---

# Simulation Loop

Each simulation tick performs a sequence of state updates.

<div align="center">

```mermaid
flowchart TD

    START["Simulation Tick"]

    READ["Read Current Swarm State"]

    TIME["Calculate Δt"]

    SCORE["Calculate UAV Fitness"]

    EPOCH{"Election Epoch?"}

    RANK["Rank Healthy Flying UAVs"]
    LEADER["Update Leader"]

    TARGET["Determine UAV Target"]

    MISSION{"Mission Active?"}

    WAYPOINT["Follow Next Waypoint"]
    SWARM["Apply Swarm Behaviour"]

    SEPARATION["Apply Inter-UAV Separation"]

    ACCEL["Calculate Acceleration"]
    LIMITA["Limit Acceleration"]

    VELOCITY["Update Velocity"]
    LIMITV["Limit Velocity"]

    POSITION["Update Position"]

    FLIGHT{"Takeoff / Landing State?"}

    BATTERY["Update Battery"]

    HISTORY["Update Flight History"]

    COMMIT["Commit Next Swarm State"]

    START --> READ
    READ --> TIME
    TIME --> SCORE
    SCORE --> EPOCH

    EPOCH -->|Yes| RANK
    RANK --> LEADER
    LEADER --> TARGET

    EPOCH -->|No| TARGET

    TARGET --> MISSION

    MISSION -->|Yes| WAYPOINT
    MISSION -->|No| SWARM

    WAYPOINT --> SEPARATION
    SWARM --> SEPARATION

    SEPARATION --> ACCEL
    ACCEL --> LIMITA
    LIMITA --> VELOCITY
    VELOCITY --> LIMITV
    LIMITV --> POSITION

    POSITION --> FLIGHT
    FLIGHT --> BATTERY

    BATTERY --> HISTORY
    HISTORY --> COMMIT
    COMMIT --> START
```

</div>

The simulation implementation calculates a timestep from `TICK_RATE_HZ`, evaluates UAV fitness, performs periodic leader selection, calculates targets, applies separation forces, limits acceleration and velocity, updates position, handles takeoff and landing states, updates battery state and stores recent flight-path history.

---

# UAV Motion Model

The current simulation uses a simplified kinematic motion model.

<div align="center">

|           Parameter          |   Value   |
| :--------------------------: | :-------: |
|        Simulation Rate       |   60 Hz   |
|            Gravity           | 9.81 m/s² |
|       Virtual UAV Mass       |  1.35 kg  |
|        Maximum Thrust        |    52.0   |
|    Linear Drag Coefficient   |    0.15   |
|  Quadratic Drag Coefficient  |   0.022   |
|        Angular Damping       |    0.22   |
|       Maximum Velocity       |  10.0 m/s |
|     Maximum Acceleration     |  4.0 m/s² |
| Collision Threshold Constant |    0.8    |
|      Communication Range     |    50 m   |
|    Base Telemetry Latency    |   15 ms   |
|   Default Takeoff Altitude   |    10 m   |

</div>

These values are simulation parameters defined in `constants.ts`. They are not presented as experimentally validated physical parameters for a particular UAV platform.

---

# Swarm Coordination

The application defines multiple swarm algorithm modes.

<div align="center">

|      Algorithm      | Role                                 |
| :-----------------: | :----------------------------------- |
|   Leader-Follower   | Leader-based swarm coordination      |
|    Boids Flocking   | Flocking behaviour                   |
|     Grid Search     | Search-pattern behaviour             |
|     Orbit Target    | Target-orbit behaviour               |
|      Aggregate      | Aggregation behaviour                |
| Threshold Consensus | Consensus-oriented behaviour         |
|    BTP Ant Colony   | Current primary simulation behaviour |

</div>

The initial simulation state is configured to use **BTP Ant Colony** as the active algorithm.

---

# UAV Fitness and Dynamic Leader Selection

The current implementation calculates a composite UAV fitness score using three components:

1. battery state
2. communication signal quality
3. motion stability

The implemented score is:

$$f_s = 0.5B + 0.3S + 0.2T$$

where:

* (B) = normalized battery percentage
* (S) = normalized RSSI score
* (T) = velocity-derived stability score

The current implementation calculates:

$$T = \max\left(0,1-\frac{|v|}{v_{max}}\right)$$

and uses the configured RSSI range to derive the normalized communication component.

<div align="center">

| Fitness Component |  Weight  |
| :---------------: | :------: |
|      Battery      |    50%   |
|   Signal Quality  |    30%   |
|  Motion Stability |    20%   |
|     **Total**     | **100%** |

</div>

During an election epoch, healthy flying UAVs are ranked by their fitness score and the highest-ranked candidate can become the next leader. The current election period is configured as **5 seconds**.

---

# BTP Ant Colony Behaviour

The current BTP Ant Colony implementation establishes a leader-oriented swarm trajectory.

The leader follows a dynamic trajectory defined using sinusoidal functions:

$$x_L(t)=35\sin(0.08t)$$

$$y_L(t)=35\cos(0.10t)$$

$$z_L(t)=25+5\sin(0.15t)$$

Followers derive their target positions from preceding UAVs with a nominal separation gap of:

$$d=6m$$

The follower heading is derived from the predecessor's velocity direction.

<div align="center">

```mermaid
flowchart LR

    LEADER["Selected Leader"]

    F1["Follower 01"]
    F2["Follower 02"]
    F3["Follower 03"]
    F4["Follower 04"]
    FN["..."]

    LEADER --> F1
    F1 --> F2
    F2 --> F3
    F3 --> F4
    F4 --> FN

    LEADER -. target relationship .-> F1
    F1 -. target relationship .-> F2
    F2 -. target relationship .-> F3
    F3 -. target relationship .-> F4
```

</div>

---

# Inter-UAV Separation

The simulation applies a separation force when airborne UAVs approach within a defined proximity threshold.

When two UAVs are within **5 metres**, a repulsive contribution is added to the acceleration calculation.

This provides a simple mechanism for maintaining spatial separation within the virtual swarm.

The separation model is intended for simulation behaviour and should not be interpreted as a complete collision-avoidance system.

---

# Mission Planning and Execution

The Pilot interface supports waypoint-based mission management.

A mission consists of a sequence of three-dimensional points:


$$P_i=(x_i,y_i,z_i)$$


When a mission is uploaded, the UAV receives the waypoint sequence and enters mission mode.

During the simulation, the current waypoint becomes the target. Once the UAV comes within the configured waypoint tolerance, that waypoint is removed and the next waypoint becomes active.

<div align="center">

```mermaid
flowchart LR

    PLAN["Mission Planning"]

    WAYPOINTS["Waypoint Sequence"]

    UPLOAD["Mission Upload"]

    UAV["UAV Mission State"]

    CHECK{"Waypoint Reached?"}

    MOVE["Continue Navigation"]

    NEXT["Select Next Waypoint"]

    COMPLETE["Mission Complete"]

    PLAN --> WAYPOINTS
    WAYPOINTS --> UPLOAD
    UPLOAD --> UAV

    UAV --> CHECK

    CHECK -->|No| MOVE
    MOVE --> UAV

    CHECK -->|Yes| NEXT

    NEXT -->|More Waypoints| UAV
    NEXT -->|No More| COMPLETE
```

</div>

The application also supports fleet-wide mission upload and individual UAV mission updates.

---

# Takeoff and Landing

The simulation includes global takeoff and landing commands.

### Takeoff

The fleet is assigned a takeoff mode and a default target altitude of:

$$h=10m$$

### Landing

The fleet can be assigned a landing mode with a target altitude of:

$$h=0m$$

The simulation then updates the vertical state until the landing condition is reached.

---

# Battery Simulation

Battery percentage is continuously updated while the UAVs are operating.

The current implementation derives the instantaneous simulated draw from UAV status and acceleration magnitude and applies the configured base battery drain.

This provides a mechanism for studying energy-aware swarm behaviour and its relationship to leader selection.

It is a **simulation model**, not a battery discharge model validated against a specific battery chemistry or UAV platform.

---

# Communication Model

Each virtual UAV maintains:

* RSSI
* communication latency
* simulated communication state

The current configuration defines:

$$R_{comm}=50m$$

and:

$$L_{base}=15ms$$

for communication range and base telemetry latency respectively.

RSSI contributes to the UAV fitness score used during leader selection.

---

# Environmental Model

The swarm state contains environmental variables representing:

<div align="center">

| Environmental Parameter | Current Representation                       |
| :---------------------: | :------------------------------------------- |
|           Wind          | X/Y vector                                   |
|        Wind Speed       | Scalar value                                 |
|           Rain          | Intensity value                              |
|       Interference      | Communication/environment interference value |

</div>

These values form part of the simulated operational environment and are also available to the AI analysis layer.

---

# 3D Visualization

The flight dashboard provides a 3D representation of the virtual swarm.

The visualization layer is built using:

* Three.js
* React Three Fiber
* React Three Drei

The 3D environment is connected directly to the simulated swarm state so that changes in UAV position and operational state can be represented interactively.

The technology stack and corresponding dependencies are defined in the repository's `package.json`.

---

# Tactical Map

The application also provides a geographic visualization using **MapLibre GL**.

The map view is designed to provide an additional spatial representation of the virtual UAV fleet and mission environment.

The geographic values used by the initial virtual UAV state are simulation/reference values and should not be interpreted as live GNSS positions.

---

# AI Operations Copilot

Aegis includes an AI-assisted operations interface using the Google GenAI SDK.

The copilot is intended to provide operational analysis based on the current swarm state.

Potential analysis inputs include:

* UAV status
* leader identity
* battery state
* signal quality
* environmental conditions
* mission state
* sensor information
* swarm behaviour

The AI layer is intended as a **decision-support and analysis interface**, not as an independent authority for controlling a physical UAV fleet.

---

# Hardware Integration Layer

The repository includes a hardware bridge abstraction intended to provide a boundary between the simulation/mission-control layer and future external communication systems.

The current project should therefore be understood as:

```text
Software Simulation
        ↓
Mission-Control Interface
        ↓
Hardware Integration Abstraction
        ↓
Future MAVLink / ROS 2 / Autopilot Integration
```

The current repository does **not** claim to provide a live physical UAV control connection.

This distinction is important for reproducibility and for accurately defining the present scope of the project.

---

# Fault-Tolerant Coordination Concept

The architecture is designed around the principle that swarm coordination should not depend permanently on one UAV.

A simplified failover sequence is:

<div align="center">

```mermaid
flowchart TD

    LEADER["Current Leader"]

    MONITOR["Monitor UAV State"]

    HEALTH{"Leader Suitable?"}

    NORMAL["Continue Coordination"]

    ELECTION["Start Leader Election"]

    RANK["Rank Healthy UAVs"]

    SELECT["Select Highest-Scoring Candidate"]

    PROMOTE["Promote New Leader"]

    RESUME["Resume Swarm Coordination"]

    LEADER --> MONITOR
    MONITOR --> HEALTH

    HEALTH -->|Yes| NORMAL

    HEALTH -->|No| ELECTION

    ELECTION --> RANK
    RANK --> SELECT
    SELECT --> PROMOTE
    PROMOTE --> RESUME
    RESUME --> NORMAL
```

</div>

The current software provides the simulation mechanisms required to investigate dynamic leader selection. Further work is required before this can be considered a validated fault-tolerant physical swarm architecture.

---

# Repository Structure

```text
final-year-project/
│
├── components/
│   ├── Architecture.tsx
│   ├── Copilot.tsx
│   ├── Dashboard.tsx
│   ├── Logs.tsx
│   ├── MapView.tsx
│   ├── PilotView.tsx
│   └── Sidebar.tsx
│
├── services/
│   ├── geminiService.ts
│   └── hardwareBridge.ts
│
├── App.tsx
├── Architecture.tsx
├── Sidebar.tsx
├── constants.ts
├── types.ts
├── index.tsx
├── index.html
├── metadata.json
├── package.json
├── tsconfig.json
├── vite.config.ts
├── .gitignore
└── README.md
```

The current repository structure and tracked files are visible on GitHub.

---

# Core Modules

<div align="center">

|        Module       | Purpose                                              |
| :-----------------: | :--------------------------------------------------- |
|      `App.tsx`      | Main application state and simulation engine         |
|   `Dashboard.tsx`   | 3D tactical swarm interface                          |
|   `PilotView.tsx`   | Mission planning and UAV interaction                 |
|    `MapView.tsx`    | Geographic tactical visualization                    |
|  `Architecture.tsx` | Architecture and coordination specification          |
|    `Copilot.tsx`    | AI-assisted swarm analysis                           |
|      `Logs.tsx`     | System event and operational logs                    |
|    `Sidebar.tsx`    | Application navigation                               |
|      `types.ts`     | Core UAV, swarm and application data structures      |
|    `constants.ts`   | Simulation parameters and virtual UAV initialization |
|  `geminiService.ts` | Google Gemini integration                            |
| `hardwareBridge.ts` | Hardware integration abstraction                     |

</div>

---

# Technology Stack

<div align="center">

|            Layer            | Technology              |
| :-------------------------: | :---------------------- |
|           Frontend          | React 19                |
|           Language          | TypeScript              |
|          Build Tool         | Vite                    |
|         3D Rendering        | Three.js                |
|     React 3D Integration    | React Three Fiber       |
|         3D Utilities        | React Three Drei        |
|           Mapping           | MapLibre GL             |
|        AI Integration       | Google GenAI SDK        |
| Mission Integration Concept | MAVLink-Oriented Bridge |
|           Runtime           | Node.js                 |

</div>

The currently declared React, Three.js, React Three Fiber, React Three Drei, Google GenAI and MapLibre GL dependencies are defined in `package.json`.

---

# Getting Started

## Prerequisites

Install:

* Node.js
* npm

---

## Clone the Repository

```bash
git clone https://github.com/ShazinHijazy/final-year-project.git
cd final-year-project
```

---

## Install Dependencies

```bash
npm install
```

---

## Configure Gemini

Create a local environment file:

```bash
touch .env.local
```

Add the required Gemini API key:

```env
GEMINI_API_KEY=your_api_key_here
```

The existing repository instructions require `GEMINI_API_KEY` for the Gemini functionality.

> Never commit API keys or other credentials to the repository.

---

## Run the Development Server

```bash
npm run dev
```

Vite will provide the local development URL in the terminal.

---

## Build the Application

```bash
npm run build
```

---

## Preview the Production Build

```bash
npm run preview
```

The available development, build and preview scripts are defined in `package.json`.

---

# Simulation Workflow

<div align="center">

```mermaid
flowchart TD

    INIT["Start Application"]

    CREATE["Create 12 Virtual UAVs"]

    STATE["Initialize Swarm State"]

    SIM["60 Hz Simulation"]

    FITNESS["Evaluate UAV Fitness"]

    LEADER["Select / Maintain Leader"]

    BEHAVIOUR["Calculate Swarm Behaviour"]

    MOTION["Update UAV Motion"]

    BATTERY["Update Battery"]

    TELEMETRY["Update Telemetry"]

    VISUALIZE["Render 3D / Map Views"]

    MISSION{"Mission Active?"}

    WAYPOINT["Process Waypoints"]

    ANALYZE["AI Operations Analysis"]

    INIT --> CREATE
    CREATE --> STATE
    STATE --> SIM

    SIM --> FITNESS
    FITNESS --> LEADER
    LEADER --> BEHAVIOUR
    BEHAVIOUR --> MOTION
    MOTION --> BATTERY
    BATTERY --> TELEMETRY
    TELEMETRY --> VISUALIZE

    VISUALIZE --> MISSION

    MISSION -->|Yes| WAYPOINT
    WAYPOINT --> SIM

    MISSION -->|No| SIM

    TELEMETRY --> ANALYZE
```

</div>

---

# Simulation Parameters

<div align="center">

|         Parameter        |  Value |
| :----------------------: | :----: |
|     Virtual UAV Count    |   12   |
|   Simulation Frequency   |  60 Hz |
|     Maximum Velocity     | 10 m/s |
|   Maximum Acceleration   | 4 m/s² |
| Default Takeoff Altitude |  10 m  |
|    Communication Range   |  50 m  |
|       Base Latency       |  15 ms |
|  Leader Election Period  |   5 s  |
| Nominal BTP Follower Gap |   6 m  |
|  UAV Separation Trigger  |   5 m  |
|     Fitness: Battery     |   50%  |
|      Fitness: Signal     |   30%  |
|    Fitness: Stability    |   20%  |

</div>

These values reflect the current implementation and are provided for transparency and reproducibility.

---

# Current Implementation Status

<div align="center">

|            Capability           |      Status     |
| :-----------------------------: | :-------------: |
|  Multi-UAV Software Simulation  |   Implemented   |
|       12-UAV Initial Swarm      |   Implemented   |
|      60 Hz Simulation Loop      |   Implemented   |
|         UAV Motion Model        |   Implemented   |
|        Takeoff / Landing        |   Implemented   |
|        Mission Waypoints        |   Implemented   |
|       Fleet Mission Upload      |   Implemented   |
|    Individual Mission Updates   |   Implemented   |
|       UAV Fitness Scoring       |   Implemented   |
|     Dynamic Leader Selection    |   Implemented   |
|     BTP Ant Colony Behaviour    |   Implemented   |
|       Inter-UAV Separation      |   Implemented   |
|        Battery Simulation       |   Implemented   |
|         Telemetry State         |   Implemented   |
|         3D Visualization        |   Implemented   |
|           Tactical Map          |   Implemented   |
|      AI Operations Copilot      |   Implemented   |
|   Hardware Bridge Abstraction   |    Prototype    |
|     Live MAVLink Connection     | Not Implemented |
|       Physical UAV Control      | Not Implemented |
|    ROS 2 Hardware Integration   |   Future Work   |
| Hardware-in-the-Loop Validation |   Future Work   |
|   Real-World Flight Validation  |   Future Work   |

</div>

---

# Research Context

The project sits at the intersection of:

* Autonomous Systems
* Swarm Robotics
* Multi-Agent Systems
* UAV Coordination
* Distributed Decision Making
* Fault-Tolerant Autonomy
* Mission Planning
* Robotics Simulation
* Human-Machine Interaction
* AI-Assisted Robotics

The software environment is intended to provide a foundation for progressively moving from interactive simulation toward systematic experimental evaluation.

---

# Experimental Evaluation Roadmap

Future experiments can evaluate the swarm using measurable parameters such as:

<div align="center">

|             Metric            | Purpose                       |
| :---------------------------: | :---------------------------- |
|    Mission Completion Rate    | Measure task success          |
|    Mission Completion Time    | Compare mission efficiency    |
|         Leader Changes        | Evaluate leadership stability |
|      Leader Recovery Time     | Measure failover behaviour    |
|       Communication Loss      | Evaluate resilience           |
|   Mean Communication Latency  | Evaluate network performance  |
|      Battery Consumption      | Compare energy efficiency     |
|         Position Error        | Measure navigation accuracy   |
|        Formation Error        | Evaluate swarm coordination   |
| Collision / Separation Events | Evaluate spatial safety       |
|         Recovery Time         | Evaluate fault response       |
|       Computational Load      | Evaluate scalability          |

</div>

These metrics can form the basis for controlled comparisons between swarm algorithms and fault scenarios.

---

# Future Development

The following areas are potential extensions of the current platform:

### Simulation

* higher-fidelity UAV dynamics
* configurable swarm sizes
* configurable communication models
* packet-loss simulation
* sensor failure injection
* communication failure injection
* battery degradation models
* environmental disturbance models
* configurable mission scenarios
* reproducible experiment configurations

### Autonomy

* additional decentralized consensus mechanisms
* improved leader-election strategies
* distributed decision making
* adaptive formation control
* collision avoidance
* cooperative exploration
* cooperative search and coverage

### Hardware Integration

* ROS 2 integration
* MAVLink telemetry integration
* PX4 / ArduPilot integration
* Software-in-the-Loop testing
* Hardware-in-the-Loop testing
* physical UAV experiments

### Research Infrastructure

* experiment recording
* automated benchmark generation
* quantitative performance comparison
* statistical analysis
* repeatable fault-injection experiments
* research dataset generation

---

# Mermaid Diagrams

The current repository does **not** contain dedicated `.mmd` Mermaid source files.

For this version of the README, Mermaid diagrams are therefore embedded directly inside the document so that the architecture and simulation logic remain visible without introducing files that do not currently exist in the repository.

A future documentation structure can separate them into:

```text
docs/
└── diagrams/
    ├── system-architecture.mmd
    ├── simulation-loop.mmd
    ├── leader-election.mmd
    ├── mission-workflow.mmd
    ├── swarm-coordination.mmd
    ├── ai-copilot-sequence.mmd
    └── hardware-integration.mmd
```

Once those files are committed, the README can be synchronized with the diagram source files.

---

# Screenshots and Visual Documentation

The repository currently does not expose a dedicated collection of application screenshots or image assets.

Screenshots should be added only after capturing the actual running application rather than using generated or unrelated imagery.

A recommended documentation structure is:

```text
docs/
└── images/
    ├── dashboard.png
    ├── swarm-simulation.png
    ├── mission-planning.png
    ├── tactical-map.png
    ├── architecture.png
    └── ai-copilot.png
```

Once these are available, they can be displayed in the README using centered HTML blocks.

---

# Interactive Simulation vs. Physical System

It is important to distinguish the current project scope from future physical deployment.

<div align="center">

|            Layer           | Current Status |
| :------------------------: | :------------- |
|    Algorithm Development   | ✅              |
|     Software Simulation    | ✅              |
|  Mission-Control Interface | ✅              |
|      Virtual Telemetry     | ✅              |
|      3D Visualization      | ✅              |
|  Geographic Visualization  | ✅              |
|    AI-Assisted Analysis    | ✅              |
|    Hardware Abstraction    | 🟡             |
| Live Autopilot Integration | 🔲             |
| ROS 2 Hardware Integration | 🔲             |
|     Physical UAV Fleet     | 🔲             |
|      Flight Validation     | 🔲             |

</div>

**Aegis is currently a research-oriented software simulation and mission-control platform.**

It is not presented as a flight-certified autonomy system.

---

# Academic and Research Profiles

<div align="center">

<table>
<tr>

<td align="center" width="25%">

### Google Scholar

<a href="https://scholar.google.com/citations?user=gjZ9LDQAAAAJ&hl=en">
<img src="https://img.shields.io/badge/Google%20Scholar-Profile-4285F4?style=for-the-badge&logo=google-scholar&logoColor=white" alt="Google Scholar">
</a>

</td>

<td align="center" width="25%">

### Academia.edu

<a href="https://independent.academia.edu/MohamedHijazyShazinHassan">
<img src="https://img.shields.io/badge/Academia.edu-Profile-41454A?style=for-the-badge" alt="Academia.edu">
</a>

</td>

<td align="center" width="25%">

### ORCID

<a href="https://orcid.org/0009-0009-9256-7824">
<img src="https://img.shields.io/badge/ORCID-Profile-A6CE39?style=for-the-badge&logo=orcid&logoColor=white" alt="ORCID">
</a>

</td>

<td align="center" width="25%">

### GitHub

<a href="https://github.com/ShazinHijazy">
<img src="https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
</a>

</td>

</tr>
</table>

</div>

---

# Author

<div align="center">

## Mohamed Hijazy Shazin Hassan

**Computer Science and Systems Engineering**
**Andhra University College of Engineering (Autonomous)**

<br>

<a href="https://github.com/ShazinHijazy">
<img src="https://img.shields.io/badge/GitHub-ShazinHijazy-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
</a>

<a href="https://www.linkedin.com/in/shazin-hijazy/">
<img src="https://img.shields.io/badge/LinkedIn-Shazin%20Hijazy-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
</a>

<a href="https://scholar.google.com/citations?user=gjZ9LDQAAAAJ&hl=en">
<img src="https://img.shields.io/badge/Google%20Scholar-Research-4285F4?style=for-the-badge&logo=google-scholar&logoColor=white" alt="Google Scholar">
</a>

<a href="https://independent.academia.edu/MohamedHijazyShazinHassan">
<img src="https://img.shields.io/badge/Academia.edu-Research-41454A?style=for-the-badge" alt="Academia.edu">
</a>

<a href="https://orcid.org/0009-0009-9256-7824">
<img src="https://img.shields.io/badge/ORCID-0009--0009--9256--7824-A6CE39?style=for-the-badge&logo=orcid&logoColor=white" alt="ORCID">
</a>

</div>

---

# Project Repository

<div align="center">

<a href="https://github.com/ShazinHijazy/final-year-project">

<img src="https://img.shields.io/badge/VIEW%20SOURCE%20CODE-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="View Source Code">

</a>

<br><br>

<a href="https://ai.studio/apps/drive/1j5D_UVH5lOHMvmKhCvZNV8YyeQrvNBrJ">

<img src="https://img.shields.io/badge/OPEN%20INTERACTIVE%20SIMULATION-AI%20STUDIO-00A86B?style=for-the-badge" alt="Open Interactive Simulation">

</a>

</div>

---

# License

A formal open-source license should be added if the project is intended to permit reuse, modification or redistribution.

---

<div align="center">

### Aegis Swarm Operations Platform

**Simulation • Swarm Coordination • Mission Control • Fault-Tolerant Autonomy**

<br>

*Developed as a research and engineering platform for multi-UAV autonomous systems.*

</div>
