# 🚦 Smart Traffic & Congestion Control – IoT System

An adaptive traffic light control system built with an ESP32 microcontroller that adjusts green light durations in real time based on vehicle queue sizes, with a live web dashboard powered by MQTT.

---

## 🧠 Overview

Traditional traffic lights operate on fixed timers regardless of actual traffic conditions. This system solves that by using ultrasonic sensors to detect and count vehicles in each lane, dynamically extending or shortening green light durations to reduce congestion — and publishing all traffic data live to a web dashboard via MQTT.

---

## ⚙️ How It Works

1. **Ultrasonic sensors** at entry and exit points of each lane detect when vehicles enter or leave
2. The ESP32 tracks a **live vehicle queue count** for each direction (WE and EW)
3. Green light duration is calculated dynamically:
   ```
   greenDuration = BASE_DURATION + (queueSize × TIME_PER_CAR)
   ```
   capped at a maximum to prevent indefinite blocking
4. Traffic state and queue counts are published to an **MQTT broker** (HiveMQ) in real time
5. A **browser-based dashboard** subscribes to MQTT topics and displays live traffic light states and queue sizes

---

## 🏗️ Project Structure

```
Smart-Traffic-IoT/
├── TL_project/
│   └── TL_project.ino     # ESP32 firmware (Arduino C++)
├── index.html             # Live monitoring dashboard
├── dashboard.html         # Alternative dashboard view
├── app.js                 # MQTT WebSocket client logic
└── style.css              # Dashboard styling
```

---

## 🚀 Getting Started

### Hardware Required

- ESP32 development board
- 4× HC-SR04 ultrasonic sensors (2 per lane direction)
- 6× LEDs (Red, Yellow, Green × 2 directions)
- Jumper wires & breadboard

### Pin Configuration

| Component | GPIO Pin |
|-----------|----------|
| TRIG Entry WE | 19 |
| ECHO Entry WE | 18 |
| TRIG Exit WE | 5 |
| ECHO Exit WE | 21 |
| TRIG Entry EW | 2 |
| ECHO Entry EW | 4 |
| GREEN WE | 14 |
| YELLOW WE | 27 |
| RED WE | 26 |
| GREEN EW | 25 |
| YELLOW EW | 33 |
| RED EW | 32 |

### Firmware Setup

1. Open `TL_project/TL_project.ino` in Arduino IDE
2. Update WiFi credentials:
   ```cpp
   const char* ssid = "YOUR_WIFI";
   const char* password = "YOUR_PASSWORD";
   ```
3. Flash to ESP32
4. Open Serial Monitor (115200 baud) to verify connection

### Dashboard Setup

Open `index.html` in any modern browser — it connects automatically to the public HiveMQ broker via WebSocket and displays live data.

---

## 📊 MQTT Topics

| Topic | Description |
|-------|-------------|
| `iot/traffic/WE/state` | Current light state for West-East (`GREEN`, `YELLOW`, `RED`) |
| `iot/traffic/EW/state` | Current light state for East-West |
| `iot/traffic/WE/queue` | Vehicle queue count for West-East lane |
| `iot/traffic/EW/queue` | Vehicle queue count for East-West lane |

---

## 🔄 Traffic Phase Logic

```
PHASE_GREEN_WE → PHASE_YELLOW_WE → PHASE_GREEN_EW → PHASE_YELLOW_EW → (repeat)
```

Phase transitions only occur when the opposing lane has a non-zero queue, preventing unnecessary light switching when one direction has no traffic.

---

## 🛠️ Tech Stack

- **C++ (Arduino)** – ESP32 firmware
- **MQTT / HiveMQ** – real-time message broker
- **HTML / CSS / JavaScript** – live web dashboard
- **Bootstrap 5** – dashboard UI

---

## 👤 Author

**Zakariya Ba Alawi**  
Software Engineering Student — Alfaisal University  
[LinkedIn](https://linkedin.com/in/zakariya-s-ba-alawi-a17977276) · [GitHub](https://github.com/zkr-523)
