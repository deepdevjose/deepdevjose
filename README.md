<p align="center">
  <img src="assets/profile-banner.svg" alt="Engineering systems banner" width="100%">
</p>

<h1 align="center">José Manuel Cortés Cerón</h1>

<p align="center">
  <strong>Applied AI & Systems Engineering</strong><br>
  Robotics · Embedded Systems · Edge Computing · Software Architecture
</p>

<p align="center">
  ICT Engineering @ ITSOEH &nbsp;·&nbsp; Academic Exchange @ XJTLU, China
</p>

<p align="center">
  <a href="https://josepo-s-portfolio.pages.dev/">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://linkedin.com/in/josemanuelcortesceron">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://github.com/deepdevjose">GitHub</a> &nbsp;·&nbsp;
  <a href="https://github.com/RetrievrGo">Retrievr</a>
</p>

---

### Engineering Profile

I design and integrate software–hardware systems, with a focus on the boundary between embedded devices, intelligent algorithms, and user-facing applications. My work spans the engineering stack: firmware and communication protocols, AI inference and data pipelines, backend services, and interactive interfaces.

I approach engineering as a systems problem. I care about explicit interfaces, predictable state transitions, fault handling, measurable performance, and reproducible validation. I distinguish carefully between simulated results, prototype behavior, and evidence collected from physical hardware.

Currently pursuing ICT Engineering at the Instituto Tecnológico Superior del Occidente del Estado de Hidalgo (ITSOEH), Mexico, alongside an academic exchange at Xi'an Jiaotong–Liverpool University (XJTLU), China.

### Engineering Practice

- **System architecture:** Decomposing multidisciplinary problems into components with explicit responsibilities and interfaces.
- **Embedded reliability:** State-machine design, telemetry, communication integrity, fault detection, and recovery workflows.
- **Applied AI:** Model evaluation, inference optimization, uncertainty-aware workflows, and edge deployment.
- **Verification:** Automated testing, hardware-in-the-loop checks where available, reproducible experiments, and evidence-based reporting.

---

### Selected Engineering Work

#### 01 / Retrievr — Autonomous Quadruped Delivery Platform

**Role:** Project Lead & Systems Architect  
**Platform:** Unitree Go2 EDU  
**Status:** Active development

Leading the system-level architecture of an autonomous delivery platform for university campuses. The project is organized around three cooperating engineering modules: the robot's navigation stack, a secure modular cargo enclosure, and an automated battery-swapping station.

**Organization:** <a href="https://github.com/RetrievrGo">github.com/RetrievrGo</a>

| Module | Scope |
|---|---|
| <a href="https://github.com/RetrievrGo/retrievr-nav"><strong>retrievr-nav</strong></a> | Mapping, path planning, and campus navigation |
| <a href="https://github.com/RetrievrGo/retrievr-box"><strong>retrievr-box</strong></a> | Modular cargo enclosure and secure delivery access |
| <a href="https://github.com/RetrievrGo/retrievr-swap"><strong>retrievr-swap</strong></a> | Automated battery-swapping station design |

<sub>ROBOTICS · AUTONOMY · SYSTEM INTEGRATION · MECHANICAL DESIGN · EMBEDDED SYSTEMS</sub>

#### 02 / CareMonitor — Local-First Wearable Monitoring System

**Scope:** ESP32 firmware · Android application · Local backend  
**Status:** Academic demonstrator with documented device and software validation

An end-to-end monitoring demonstrator connecting physical sensors to a local care platform. Sensor readings travel from an ESP32 over Bluetooth Classic SPP to an Android application, then through HTTPS to a local FastAPI service. The system includes account-scoped encrypted queues, authentication, role-based access, caregiver linking, and local data storage.

```mermaid
flowchart LR
    A["Sensors + ESP32"] -->|"Bluetooth Classic SPP"| B["Android application"]
    B -->|"HTTPS / TLS"| C["Local FastAPI backend"]
    C --> D["SQLite storage"]
    C --> E["Caregiver notifications"]
```

The documented validation record includes 248 Python tests, 3,381 JVM checks, 24 isolated HTTPS checks, and 7,198 UI checks. A separate physical sensor check recorded 25 JSON packets at 1 Hz with zero parsing errors. These are distinct test scopes, not a clinical validation or a single end-to-end certification campaign.

<a href="https://github.com/deepdevjose/Older-Monitoring-Wearable">View repository ↗</a>

<sub>ESP32 · BLUETOOTH CLASSIC · ANDROID · KOTLIN · FASTAPI · HTTPS · SQLITE · EMBEDDED SENSING</sub>

#### 03 / InMotion — Fault-Aware Embedded Control Prototype

**Architecture:** STM32 safety controller · ESP32-S3 gateway · ESP32 sensor node

An academic infusion-pump prototype focused on fault-aware control and recovery. The architecture separates safety-critical state handling on an STM32L5 controller from gateway, telemetry, and environmental sensing functions. The work explores explicit degraded and recovery states, anomaly detection, authenticated messaging, and operator-visible status.

<sub>STM32L5 · ESP32-S3 · STATE MACHINES · TELEMETRY · ANOMALY DETECTION · SYSTEM SAFETY</sub>

#### 04 / ORCHESTRA — Multi-Agent Predictive Maintenance Research

A simulation-based research framework for human-centred predictive maintenance scheduling in laser-welding environments. The pipeline combines process-data generation, maintenance-urgency estimation, predictive modelling, uncertainty-triggered human review, and scheduling-policy evaluation.

The reproducible research package includes a five-seed E1–E9 evaluation, 7,200 simulated records across 180 cases, out-of-distribution scenarios, baseline comparisons, ablations, sensitivity analysis, and audit traces. The current evidence is simulation-only; it does not claim real production-cell validation or a study with human operators.

<a href="https://github.com/deepdevjose/ORCHESTRA">View repository ↗</a>

<sub>PYTHON · XGBOOST · UNCERTAINTY ESTIMATION · MULTI-AGENT SYSTEMS · EXPERIMENTAL DESIGN</sub>

#### 05 / Vision-Language Runtime — Browser-Based Edge Inference

A browser-based vision-language runtime built around FastVLM-0.5B. It uses WebGPU, Transformers.js, and ONNX Runtime to process camera input locally, without sending camera frames to an application backend. The implementation focuses on inference orchestration, runtime state management, recovery paths, and GPU-aware execution.

<a href="https://github.com/deepdevjose/Vision-Language-Runtime">View repository ↗</a>

<sub>FASTVLM · WEBGPU · ONNX RUNTIME · TRANSFORMERS.JS · COMPUTER VISION</sub>

#### 06 / Virtual Museum of Byron Gálvez — Real-Time 3D Experience

An interactive digital-heritage experience that combines architectural reconstruction, spatial navigation, physically based materials, and browser-based 3D rendering. The project explores how real-time graphics and web technologies can be used to present cultural spaces and artworks.

<a href="https://github.com/deepdevjose/Byron-s-virtual-museum">View repository ↗</a>

<sub>THREE.JS · WEBGL · PBR · BLENDER · REAL-TIME RENDERING</sub>

---

### Research Infrastructure

#### SMAL — GPU-Accelerated Engineering Workstation

I designed and currently administer a shared Linux workstation for AI, robotics, and software development. The environment is based on Fedora Linux and NVIDIA GPU computing, with isolated user accounts, controlled shared storage, SSH access, and Tailscale-based remote connectivity.

<sub>FEDORA LINUX · NVIDIA GPU COMPUTING · SYSTEM ADMINISTRATION · SSH · TAILSCALE</sub>

---

### Technical Domains

| Area | Technologies and methods |
|---|---|
| **Languages** | C, C++, Python, JavaScript, TypeScript, Kotlin |
| **AI & inference** | PyTorch, ONNX Runtime, TensorRT, Transformers.js, WebGPU, XGBoost |
| **Embedded & robotics** | ESP32, STM32, Unitree Go2 EDU, VEX V5, MQTT, Bluetooth SPP |
| **Backend & applications** | FastAPI, Node.js, React, Android |
| **3D & visualization** | Three.js, WebGL, PBR, Blender |
| **Systems** | Fedora Linux, NVIDIA GPU stack, networking, SSH, Tailscale |

---

### Leadership & Recognition

- **VEX Robotics:** National 2nd place — Push Back; National 6th place — High Stakes, with the ITSOEH team.
- **IBM Z Student Ambassador:** Technical community engagement and learning.
- **Founder, bitbybit:** Open-source initiative for programming and AI education.

<a href="https://github.com/orgbitbybitdevs">bitbybit on GitHub ↗</a>

---

<p align="center">
  <strong>Engineering is not just making components work.</strong><br>
  <sub>It is designing how the whole system behaves, fails, recovers, and proves itself.</sub>
</p>

<p align="center">
  <a href="mailto:deepdevjose@itsoeh.edu.mx">deepdevjose@itsoeh.edu.mx</a>
</p>
