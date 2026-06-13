# OpenAegis

### Open-Source Distributed Autonomous Flight Computer Platform

OpenAegis is an advanced open-source autonomous flight computer architecture designed for next-generation UAVs, autonomous aerial systems, and intelligent robotic platforms.

Unlike traditional flight controllers, OpenAegis is built around a **distributed multi-processor architecture**, combining redundant flight control, artificial intelligence, communication management, and safety supervision into a fault-tolerant computing platform.

The project aims to provide a professional-grade reference design for engineers, researchers, and developers working on autonomous systems.

---

## Vision

Modern autonomous aerial systems require more than a single flight controller.

OpenAegis introduces a modular architecture where multiple processors collaborate to:

* Execute autonomous missions
* Detect and avoid obstacles
* Validate critical decisions
* Manage communications
* Monitor system health
* Ensure safe operation under failure conditions

The ultimate goal is to create a fully open-source autonomous computing platform capable of supporting future UAV, UGV, and robotic applications.

---

## Key Features

### Distributed Computing Architecture

OpenAegis separates critical system functions into dedicated processing domains:

* Flight Control
* Artificial Intelligence
* Communication Management
* Safety Supervision
* Power Management

---

### Redundant Flight Control

Two independent flight controllers continuously validate each other.

Features:

* Independent sensor fusion
* Redundant navigation calculations
* Cross-validation logic
* Fault-tolerant operation

---

### AI-Assisted Autonomy

Dual AI computing nodes provide:

* Object detection
* Obstacle avoidance
* Visual navigation
* Route planning
* Mission execution
* SLAM support

---

### Safety-First Design

A dedicated Safety Supervisor acts as the highest authority in the system.

Capabilities:

* Health monitoring
* Voting validation
* Emergency response
* Power isolation
* Failsafe management

---

### Fault-Tolerant Architecture

Designed according to the principle:

> No Single Point of Failure

Examples:

* Flight Controller A failure → Flight Controller B takeover
* AI failure → Autonomous mode disabled
* Communication loss → Return-To-Home
* Critical system failure → Emergency recovery procedures

---

## System Architecture

![System Architecture](images/openaeigis_system_architecture.png)
![System Architecture](images/openaeigis_decision_voting_architecture.png)
![System Architecture](images/openaeigis_safety_fault_management.png)
![System Architecture](images/openaeigis_hardware_power_architecture.png)
![System Architecture](images/openaeigis_software_architecture.png)


OpenAegis is composed of six primary computing nodes:

| Module                 | Function                 |
| ---------------------- | ------------------------ |
| Flight Controller A    | Primary flight control   |
| Flight Controller B    | Redundant flight control |
| AI Computer A          | Autonomous navigation    |
| AI Computer B          | AI validation            |
| Communication Computer | Telemetry & networking   |
| Safety Supervisor      | System authority         |

---

## Documentation

Project documentation follows a professional systems engineering approach.

### Architecture Documents

| Document                                                                                          | Description                          |
| ------------------------------------------------------------------------------------------------- | ------------------------------------ |
| [System Architecture Specification (SAS)]                                                         | Complete system-level architecture   |
| [Decision Architecture]                                                                           | Distributed decision-making strategy |
| System Block Diagram                                                                              | High-level architecture overview     |
| Power Architecture                                                                                | Power distribution overview          |

---

### Hardware Documents

| Document                                                                                          | Description                |
| ------------------------------------------------------------------------------------------------- | -------------------------- |
| [Hardware Partitioning Specification (HPS)]                                                       | Hardware module definition |
| [Interface Control Document (ICD)                                                                 | Inter-board interfaces     |
| [Power Tree Specification]                                                                        | Power architecture         |
| [PCB Stack-up Definition]                                                                         | PCB design rules           |

---

### Safety Documents

| Document         | Description                     |
| ---------------- | ------------------------------- |
| Safety Concept   | System safety philosophy        |
| Fault Management | Failure handling strategy       |
| Voting System    | Distributed decision validation |

---

## Hardware Architecture

Current hardware architecture includes:

### Flight Controller Module

* STM32H743
* STM32H753
* Triple IMU support
* Redundant GNSS support
* CAN-FD communication
* High-speed sensor fusion

### AI Computing Module

* NVIDIA Jetson Orin NX
* Gigabit Ethernet
* Camera interfaces
* Autonomous navigation

### Communication Module

* Compute Module 4
* LTE / 5G support
* MAVLink routing
* Ground station communication

### Safety Supervisor

* STM32G474
* Hardware watchdog
* Power supervision
* Emergency authority

### Power Distribution Module

* Multi-rail architecture
* Current monitoring
* Fault isolation
* Power sequencing

---

## Communication Architecture

### CAN-FD Backbone

Used for:

* Flight commands
* Safety messages
* Health monitoring
* Voting decisions

### Gigabit Ethernet Backbone

Used for:

* AI processing
* Video streaming
* Mapping
* High-bandwidth telemetry

---

## Development Status

### Phase 1 — System Engineering

* [x] System Architecture Specification
* [x] Hardware Partitioning Specification
* [x] Interface Control Document
* [x] Power Tree Definition

### Phase 2 — Hardware Design

* [ ] Flight Controller Schematic
* [ ] AI Carrier Board
* [ ] Communication Board
* [ ] Safety Supervisor Board
* [ ] Power Distribution Board

### Phase 3 — PCB Development

* [ ] Layout Design
* [ ] Design Verification
* [ ] Prototype Manufacturing

### Phase 4 — Embedded Software

* [ ] Flight Control Firmware
* [ ] Communication Stack
* [ ] Safety Supervisor Firmware

### Phase 5 — Autonomy Software

* [ ] Navigation System
* [ ] Obstacle Avoidance
* [ ] Mission Manager
* [ ] Autonomous Decision Engine

---

## Repository Structure

```text
OpenAegis/
├── architecture/
├── document/
├── hardware/
├── safety/
└── software/
```

---

## Future Roadmap

Planned future capabilities:

* Radar integration
* LiDAR integration
* Vision-based landing
* Swarm networking
* Autonomous docking
* Multi-vehicle coordination
* SATCOM connectivity

---

## Author

  **E. Mert Çakır**
Hardware Design Engineer

---

## License

License selection is currently under evaluation.

The project will be released under an open-source license following the initial hardware architecture phase.
