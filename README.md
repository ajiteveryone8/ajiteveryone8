# Ajit Choudhary

Reference architectures for **medical and clinical device systems**
that scale from **edge hardware to cloud platforms**.

This GitHub serves as a technical landing page for **Senior Engineers,
Principal Architects, and R&D teams** building performance-critical,
device-centric platforms used in real clinical environments.

---

## 🎯 Scope & Intent

The repositories here are **reference architectures**, not product SDKs.

They demonstrate:
- How complex medical devices are structured at a system level
- How real-time data flows from hardware → software → cloud
- How long-lived platforms are designed for accuracy, traceability, and maintainability

The focus is on **architecture, boundaries, and design decisions**.

---

## 🧠 Core Capabilities

### Device & Edge Systems
- Multi-device and multi-camera architectures  
- High-FPS real-time acquisition (30–120+ FPS)  
- Sensor ingestion (IMU, gyroscope, serial devices)  
- Deterministic threading and performance control  
- Plugin-based hardware abstraction models  

### Data Processing & Analysis
- Timestamped streaming pipelines  
- Synchronization and buffering strategies  
- Signal-processing-ready data models  

### Device → Cloud Platforms
- Local-first execution with cloud parity  
- Telemetry pipelines from device to backend  
- Containerized deployment models  

### System Architecture & Governance
- Modular, replaceable components  
- Policy-driven decision and rule engines  
- Designs suitable for regulated medical environments  

---

## 🛠 Technologies

**Languages:** C#, Python, C++, JavaScript  
**Desktop & Edge:** .NET (WPF, WinForms), high-performance multithreading  
**Vision & Data:** OpenCV / EmguCV, real-time frame pipelines  
**Hardware:** USB cameras, IMU, serial & wireless devices  
**Platform:** Docker, local-first + cloud-ready architectures, SQLite  

---

## 📌 Pinned Reference Architectures

### 🔹 Device-Side & Real-Time Systems
- **[multicam-120-fps-wpf](https://github.com/ajiteveryone8/multicam-120-fps-wpf)**  
  High-FPS, multi-camera medical desktop reference architecture focusing on
  performance, threading, and extensibility.

- **[device-connect-architecture](https://github.com/ajiteveryone8/device-connect-architecture)**  
  Plugin-based connectivity layer showing how diverse medical devices can be
  integrated behind a stable, unified API.

---

### 🔹 Device → Cloud Platform
- **[device-telemetry-platform](https://github.com/ajiteveryone8/device-telemetry-platform)**  
  End-to-end reference for device telemetry, local execution, and
  cloud deployment using the same containerized stack.

---

### 🔹 Sensor Ingestion & Operator Systems
- **[real-time-gyro-sensor-streaming-tool](https://github.com/ajiteveryone8/real-time-gyro-sensor-streaming-tool)**  
  Lightweight reference for streaming sensor data from mobile or embedded
  devices to desktop systems for inspection and analysis.

- **[dual-headset-instruction-prototype](https://github.com/ajiteveryone8/dual-headset-instruction-prototype)**  
  Controlled audio-routing prototype for operator-assisted instruction
  systems in clinical or training environments.

---

### 🔹 Policy & System Governance
- **[policy-driven-decision-engine](https://github.com/ajiteveryone8/policy-driven-decision-engine)**  
  Demonstrates separation of policy and rules from implementation logic
  in long-lived, regulated platforms.

---

## 🧭 Design Philosophy

- Architecture before features  
- Accuracy before convenience  
- Deterministic behavior over hidden abstractions  
- Clear separation between hardware, software, and policy  

---

## 📫 Contact

- LinkedIn: https://www.linkedin.com/in/ajit-choudhary-52319679/
- Email: ajiteveryone8@gmail.com
