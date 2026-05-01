<img width="1254" height="1254" alt="image" src="https://github.com/user-attachments/assets/d9f58798-84c6-4e1c-8f68-624486fe3593" />

# EdgeMind 🚗⚡

**Edge AI System for Sensor Fusion (LiDAR + Radar)**

---

## 🚀 Overview

EdgeMind is a lightweight edge AI framework designed for **real-time sensor fusion** using LiDAR and Radar data.
It focuses on **low-latency inference, efficient preprocessing, and deployable edge pipelines**.

This project simulates real-world systems used in:

* Autonomous driving
* ADAS (Advanced Driver Assistance Systems)
* Industrial robotics

---

## 🧱 Project Structure

```text
edgemind/
│
├── data/           # Sensor simulation (LiDAR, Radar)
├── models/         # Fusion model + preprocessing
├── inference/      # Real-time inference engine
├── edge/           # Deployment & monitoring
├── experiments/    # Latency & accuracy benchmarks
├── docs/           # System design & constraints
```

---

## ⚙️ Core Components

### 🔹 Data Simulation

* `lidar_simulator.py` → Generates point cloud data
* `radar_simulator.py` → Simulates velocity & distance

### 🔹 Models

* `fusion_model.py` → Combines LiDAR + Radar features
* `preprocessing.py` → Data normalization & filtering

### 🔹 Inference Engine

* Real-time processing pipeline
* Optimization for edge deployment

### 🔹 Edge Layer

* Deployment scripts
* Monitoring system (latency, drift)

### 🔹 Experiments

* Latency benchmarking
* Accuracy evaluation

---

## 🏃 Getting Started

### 1. Create virtual environment

```bash
python -m venv edgemind
```

### 2. Activate

```bash
# Windows
.\edgemind\Scripts\Activate.ps1

# Linux / Mac
source edgemind/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run Example (Coming Soon)

```bash
python -m inference.real_time_engine
```

---

## 📊 Benchmark Goals

| Metric     | Target    |
| ---------- | --------- |
| Latency    | < 100ms   |
| Accuracy   | > 92%     |
| Throughput | Real-time |

---

## 🏗️ Design Principles

* Edge-first architecture
* Low latency, high efficiency
* Modular and scalable
* Real-world applicability

---

## 🧪 Future Enhancements

* [ ] ROS integration
* [ ] Real sensor data (Velodyne, TI Radar)
* [ ] Model quantization (INT8)
* [ ] GPU / Edge TPU support
* [ ] Streaming pipeline

---

## 📄 License

MIT License

---

## 👤 Author

Built by **Shrikrishna Das**
