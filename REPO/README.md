<p align="center"><img src="screenshots/banner.png" alt="SeedSafe dashboard on laptop and phone" width="100%"></p>

<div align="center">

# 🌾 SeedSafe

### Smart IoT monitoring for safe seed storage

SeedSafe watches a seed warehouse around the clock. It tracks temperature, humidity, water leaks and the door, and alerts the storekeeper the moment conditions turn risky, even when Wi-Fi is down.

[**Live demo**](https://seedsafe.onrender.com) · [Features](#features) · [How it works](#how-it-works) · [Hardware](#hardware)

![ESP32](https://img.shields.io/badge/ESP32-IoT-E7352C?logo=espressif&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-dashboard-61DAFB?logo=react&logoColor=black)
![Render](https://img.shields.io/badge/Hosted%20on-Render-46E3B7?logo=render&logoColor=black)

</div>

<p align="center"><img src="screenshots/hero.png" alt="SeedSafe home page" width="100%"></p>

---

## The problem

Seed is a living product. In a warm, humid godown it absorbs moisture, starts to respire and heats up. Mould and insects follow, and germination drops.

Most small and mid size seed stores still rely on a wall thermometer and a weekly check. Nobody watches at night, on holidays or during heavy rain, so damage is usually found only when it is too late.

## The solution

SeedSafe is a low cost sensor unit plus a web dashboard that:

- Monitors **temperature, humidity, water leakage and door status** 24x7
- Uses **safe limits for each seed type**
- Raises **instant alerts** on site and remotely
- **Keeps working offline** and uploads data when the network returns

---

## Features

| | Feature | Details |
|---|---|---|
| 🌡️ | Live monitoring | Temperature and humidity from every zone, with the hottest and most humid spot named |
| 🌱 | Seed presets | Ready limits for rice, wheat, maize, pulses, groundnut and vegetable seed |
| 🚨 | Smart alerts | Warning and critical levels that escalate, and clear only when the condition clears |
| 💧 | Leak and door watch | Instant alarm for water on the floor or a door left open |
| 📶 | Offline first | About 1 hour of readings buffered on the device without Wi-Fi |
| 📈 | Trend forecast | 2 hour temperature and humidity outlook from recent readings |
| 📄 | Reports | History graphs, CSV export and PDF batch reports |
| 🌐 | Local languages | English, Kannada and Hindi |

<img src="screenshots/features.png" alt="SeedSafe features section" width="100%">

---

## Live demo

👉 **[seedsafe.onrender.com](https://seedsafe.onrender.com)**

The demo dashboard generates **simulated sensor data** every 2 seconds. Try these scenario buttons:

| Button | What happens |
|---|---|
| Heat wave | Temperature rises past the warning and critical limits |
| Humidity spike | Humidity crosses the selected seed's limit |
| Water leak | Critical leak alert |
| Open door | Door warning |
| Sensor offline | One zone stops reporting |
| Normal | Everything returns to safe levels |

You can also change the seed type to see the limits change, and acknowledge alerts.

### Normal conditions
<img src="screenshots/dashboard-normal.png" alt="Dashboard in normal state" width="100%">

### Humidity spike and water leak
Status turns **Critical**, zones turn red and alerts appear with an Acknowledge button.

<img src="screenshots/dashboard-alerts.png" alt="Dashboard with critical alerts" width="100%">

### Heat wave
Temperature climbs past the 30°C limit on the live chart and every zone shows a warning.

<img src="screenshots/heat-wave.png" alt="Heat wave scenario on the live chart" width="100%">

### On mobile
<p align="center"><img src="screenshots/mobile.png" alt="Mobile view of the dashboard" width="300"></p>

> Screenshots are from the live demo, which uses simulated sensor data.

---

## How it works

```
 ┌──────────────┐    ┌──────────────────┐    ┌───────────────┐    ┌─────────────────┐
 │   Sensors    │──▶ │ ESP32 controller │──▶ │ FastAPI server│──▶ │ React dashboard │
 │ temp, RH,    │    │ limits, buzzer,  │    │ readings,     │    │ live updates,   │
 │ leak, door   │    │ TFT, offline log │    │ alerts, users │    │ reports         │
 └──────────────┘    └──────────────────┘    └───────────────┘    └─────────────────┘
                              │
                     local alarm works
                     even without Wi-Fi
```

1. **Sense:** sensors read the warehouse air, seed temperature, floor and door.
2. **Decide:** the ESP32 compares readings with the limits for the stored seed.
3. **Alert:** buzzer and screen on site, notifications on the dashboard.
4. **Send:** readings uploaded every 30 seconds, and instantly on leak or door events.
5. **Show:** the dashboard displays live data, history and reports.

---

## Hardware

<p align="center"><img src="screenshots/hardware-unit.png" alt="SeedSafe controller unit with sensors" width="80%"><br><sub>Concept render of the SeedSafe unit</sub></p>

| Component | Purpose |
|---|---|
| ESP32 DevKit V1 | Main controller with Wi-Fi |
| SHT31 sensors | Temperature and humidity |
| DS18B20 probes | Temperature inside seed sacks |
| Water leak sensor | Floor water detection |
| Reed switch | Door open or closed |
| ILI9341 TFT display | Local status screen |
| Buzzer | Local alarm |
| FRAM and DS3231 RTC | Offline storage and accurate time |

---

## Tech stack

| Layer | Technology |
|---|---|
| Firmware | Arduino C++ on ESP32 |
| Backend | Python, FastAPI, SQLite or PostgreSQL, JWT auth |
| Frontend | React, TypeScript, Vite, WebSocket |
| Demo site | HTML, CSS, JavaScript |
| Hosting | Render (static site) |

---

## Run the demo locally

No build step is needed.

```bash
git clone https://github.com/mnsh-techy/seedsafe.git
cd seedsafe
```

Then open `index.html` in any browser.

## Deploy on Render

1. Create a **Static Site** on [render.com](https://render.com) from this repo.
2. Leave the build command empty.
3. Set the publish directory to `.`

`render.yaml` is included, so Render can also set this up automatically.

---

## Roadmap

- [x] Working prototype and live dashboard
- [ ] Field pilot in a real seed store
- [ ] SMS and WhatsApp alerts
- [ ] Multiple zones per unit
- [ ] Automatic ventilation control (in development)

---

## Team

| Name | Role |
|---|---|
| Your name | Hardware and firmware |
| Teammate | Backend |
| Teammate | Frontend and design |

---

<div align="center">

**SeedSafe** · Keeping every seed safe until sowing day

</div>
