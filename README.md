# Embedded Vision — Automated PCB Component Inspection System (EV-SIM)

An interactive, high-fidelity 3D digital twin simulation and engineering architecture of an **Embedded Vision-Based Automated PCB Component Inspection System** deployed above an industrial electronics manufacturing conveyor line.

![Inspection Active](https://img.shields.io/badge/Status-Simulation_Active-00E676?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Raspberry_Pi_5-C51A4A?style=flat-square)
![Optics](https://img.shields.io/badge/Optics-Dual_Stereo_IMX708-4FC3F7?style=flat-square)
![Standard](https://img.shields.io/badge/Standard-IPC--A--610G-FFD740?style=flat-square)
![Stack](https://img.shields.io/badge/Tech-Three.js_|_WebGL-black?style=flat-square)

---

## Quick Start

### 1. Launch the Local Server
Make sure Node.js is installed, then run:

```powershell
node server.js
```

### 2. Open the Simulation
Navigate to [http://localhost:8080/](http://localhost:8080/) in your browser.

---

## System Overview

```
                           +-------------------------------------+
                           |    Overhead 2020 Aluminum Rail      |
                           +------------------+------------------+
                                              |
                   +--------------------------+--------------------------+
                   |                                                     |
       +-----------v-----------+                             +-----------v-----------+
       |   Articulated Arm L   |                             |   Articulated Arm R   |
       +-----------+-----------+                             +-----------+-----------+
                   |                                                     |
       +-----------v-----------+   Dual CSI Ribbon Cables    +-----------v-----------+
       | Raspberry Pi Camera L | <=========================> | Raspberry Pi Camera R |
       |   + Ring Illumination |       into Pi 5 Case        |   + Ring Illumination |
       +-----------+-----------+                             +-----------+-----------+
                   \                                                     /
                    \   Overlapping FOV Inspection Zone (~60 deg)       /
                     \                                                 /
    ==================v===============================================v==================
    [ Conveyor Belt ===> [PCB #001] ===> [PCB #002 (DEFECT)] ===> [PCB #003] ===> ]
    =====================================================================================
```

### Hardware Components
* **Compute Core:** Raspberry Pi 5 (8GB) with quad-core Cortex-A76 @ 2.4GHz in an IP54 enclosure with a transparent polycarbonate inspection lid.
* **Dual Cameras:** Two Sony IMX708 autofocus camera modules mounted on articulated arms angled inward at 12° to eliminate component shadow occlusion.
* **Illumination:** Synchronized high-CRI LED ring lights with cross-polarization to extinguish solder glare.
* **Conveyor Interface:** Optocoupled rotary encoder triggering for motion-blur-free capture up to 0.5 m/s.

---

## 3D Simulation Features

* **Real-Time 3D Rendering:** Built with Three.js r162 and WebGL 2.0 with ACES Filmic tone mapping and soft shadow maps.
* **Detailed PCB Modeling:** Procedurally generated dual-layer circuit boards with IC chips, electrolytic and SMD capacitors, resistors, diodes, and copper trace layouts.
* **Defect Injection & AI Overlays:** Automatic generation and detection of real-world manufacturing defects (missing parts, skewed ICs, solder bridges, lifted pads, tombstoning) with 3D red wireframe bounding boxes.
* **Interactive Navigation:** Orbit, pan, and zoom controls plus preset camera views (`Perspective`, `Top-down`, `Side View`, `Close-up`).
* **Conveyor Speed Control:** Variable speed slider ($0.0\times$ to $3.0\times$) and run/stop toggle.
* **Live Camera Feeds:** Offscreen WebGL-rendered viewports simulating real-time video streaming from `CAM-L` and `CAM-R`.
* **Telemetry HUD:** Live tracking of Total Inspected, Pass/Fail counts, Yield Rate %, Defect counts, and FPS.
* **Responsive UI:** Quick-access `CTRL` and `DATA` drawer overlays optimized for desktop and mobile viewports.

---

## File Structure

```
embedded vision/
├── index.html            # Main 3D simulation with Three.js & CSS2D overlays
├── server.js             # Zero-dependency local Node.js HTTP server
├── DOCUMENTATION.md      # Comprehensive technical architecture & deployment guide
├── README.md             # Project overview and quickstart guide
└── .claude/
    └── launch.json       # Dev server launch configuration
```

---

## Documentation

For in-depth specifications, optical triangulation geometry, defect taxonomy (IPC-A-610), deep learning pipeline details, Bill of Materials (BOM), and factory deployment instructions, refer to [DOCUMENTATION.md](DOCUMENTATION.md).
