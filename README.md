<div align="center">

<img src="docs/banner.jpg" alt="GrowVision Smart IoT Greenhouse Monitoring Banner" width="100%" />


# GrowVision | منصة مراقبة الصوب الزراعية الذكية (IoT)

**نظام متكامل لمراقبة وتحليل بيئة الصوب الزراعية لحظياً — Full-Stack ESP32 + MQTT + Django + Next.js IoT Monitoring Platform**

[![Next.js](https://img.shields.io/badge/Next.js-TypeScript-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![Django](https://img.shields.io/badge/Django-Python_Backend-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com)
[![MQTT](https://img.shields.io/badge/Protocol-MQTT_Broker-660066?style=for-the-badge&logo=eclipsemosquitto&logoColor=white)](https://mqtt.org)
[![ESP32](https://img.shields.io/badge/Hardware-ESP32_Sensors-E7352C?style=for-the-badge&logo=espressif&logoColor=white)](https://www.espressif.com)

[✨ Features](#-about-growvision-عن-المشروع) · [🏗️ Architecture](#-architecture--tech-stack) · [📡 MQTT Simulator](#-running-the-mqtt-simulator) · [🚀 Getting Started](#-getting-started)

</div>

---

## ✨ About GrowVision (عن المشروع)

**GrowVision** is a full-stack IoT platform engineered to monitor real-time greenhouse environmental telemetry (temperature, humidity, soil moisture, and light levels) using **ESP32 microcontrollers**, an **MQTT cloud broker**, a **Django backend ingestion service**, and a **Next.js TypeScript dashboard**.

- 📡 **Real-Time Telemetry Pipeline:** Streams live sensor packets from ESP32 nodes (or the included Python `mqtt_simulator.py`) over MQTT to the backend.
- 🧠 **Django Backend Processing:** Stores, validates, and serves historical and live environmental metrics through structured REST endpoints.
- 📊 **Next.js Visualization Dashboard:** Clean web interface for monitoring sensor status, thresholds, and greenhouse conditions in real time.
- 🧪 **Hardware-Free Local Testing:** Ships with `mqtt_simulator.py` so the full end-to-end IoT pipeline can be tested without physical sensors attached.

---

## 🏗️ Architecture & Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Edge / IoT Layer** | ESP32 Microcontroller · Environmental Sensors · `mqtt_simulator.py` |
| **Messaging Protocol** | MQTT Broker (Pub/Sub Telemetry) |
| **Backend API** | Python · Django · Django REST Framework |
| **Frontend Dashboard** | Next.js · React · TypeScript · CSS |

```text
IOT-project/
├── growvision_backend/    # Django backend service & MQTT telemetry ingestion
├── pro/                   # Next.js TypeScript monitoring dashboard
├── mqtt_simulator.py      # Simulated ESP32 MQTT sensor publisher for local testing
├── requirements.txt       # Python backend dependencies
└── package.json           # Node/Next.js dependencies
```

---

## 🚀 Getting Started

### 1. Backend Setup (Django)

```bash
git clone https://github.com/zxrelking/IOT-project.git
cd IOT-project
python -m venv .venv
# Windows: .venv\Scripts\activate  |  macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cd growvision_backend
python manage.py migrate
python manage.py runserver
```

### 2. Frontend Setup (Next.js)

```bash
cd pro
npm install
npm run dev
```

### 3. Running the MQTT Simulator

```bash
python mqtt_simulator.py
```

---

<div align="center">
  <sub>Built with ❤️ using ESP32, MQTT, Django & Next.js — <strong>GrowVision IoT Platform</strong></sub>
</div>
