# GPS-Denied Positioning and Shared Mapping

A wearable sensing system that tracks position and builds a live map of its surroundings where GPS cannot be used, and shares that map between people in real time.

## Overview

GPS fails exactly where it is needed most: inside collapsed buildings, smoke-filled structures, tunnels, dense urban canyons, and areas where signals are jammed or spoofed. This project builds a low-cost embedded node that estimates its own position without GPS, maps the space around it, and shares that picture with other nodes and remote helpers in one aligned map.

## The Problem

- Responders and field teams lose positioning the moment they go indoors or underground.
- Hazards, obstacles and safe paths are hard to communicate when nobody shares a common map.
- Existing indoor positioning solutions are expensive, depend on pre-installed infrastructure, or are not built for rough conditions.

## How It Works

1. **Inertial sensing.** An IMU (accelerometer and gyroscope) tracks motion and orientation on a bare-metal STM32 microcontroller.
2. **Sensor fusion.** Complementary, Madgwick or Kalman-style filters combine sensor data to estimate orientation and reduce drift.
3. **Drift correction.** UWB ranging between nodes provides distance measurements to correct the position error that inertial sensing accumulates.
4. **Mapping.** SLAM and odometry methods build a map of the space as the wearer moves through it.
5. **Shared map.** Nodes exchange data over a radio link and align their maps, so a team and remote helpers see one common picture with hazards and safe paths marked.
6. **Pre-mapping (optional).** Drones can map an area ahead of time to give the system a starting map.

## Key Features

- GPS-free position and orientation estimation
- Live mapping of the surrounding space
- Hazard, obstacle and safe-path overlay on the map
- Multi-node map sharing with remote helper view
- Low-cost hardware, bare-metal firmware written in C
- Deterministic, real-time-friendly embedded code

## Use Cases

- **Disaster response:** search and rescue in collapsed or smoke-filled buildings
- **Defence:** navigation and shared situational awareness where GPS is denied or jammed
- **Industry and healthcare:** navigation in large facilities, tunnels, mines and hospitals

## System Architecture

```
  Wearable node                              Other nodes / remote helpers
 ┌─────────────────────────┐
 │ IMU ──► STM32 firmware  │   radio link    ┌──────────────────────┐
 │ UWB ──► sensor fusion   │ ◄─────────────► │ Shared aligned map   │
 │ (position + orientation)│                 │ hazards, safe paths  │
 └─────────────────────────┘                 └──────────────────────┘
```

## Hardware

| Component | Purpose |
|-----------|---------|
| STM32 Nucleo-64 (F401RE) | Main processing node |
| MPU-6050 IMU | Motion and orientation sensing |
| UWB modules (DW3000 class) | Node-to-node ranging for drift correction |
| ESP32 | Radio link between nodes |

## Tech Stack

- **Firmware:** C, bare-metal (register-level drivers for UART and I2C, no HAL)
- **Tooling:** arm-none-eabi-gcc, OpenOCD
- **Analysis and visualisation:** Python
- **Algorithms:** complementary, Madgwick and Kalman filters; SLAM and odometry on public datasets

## Repository Structure

```
.
├── firmware/    STM32 bare-metal code: drivers, filters, packet protocol
├── tools/       Python scripts for logging, plotting and analysis
├── data/        Sensor logs and plots
├── docs/        Problem statement, design notes, interview log
└── README.md
```

## Project Status

In active development, started November 2026. Work is currently at the firmware foundation stage (register-level drivers and IMU data acquisition). Milestones and results are documented in `docs/` as they are completed.

## Limitations

Low-cost IMUs drift, so inertial tracking alone loses accuracy over time. Measuring this drift and correcting it with ranging is a core part of the project. Results come from bench tests and public datasets, not field trials. 
````
