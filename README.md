# 💧 AQUADROP – Smart Rainwater Harvesting & Management System

A web dashboard to track, manage and make better use of harvested rainwater.

**Live demo:** https://thanushka13.github.io/Smart-Rainwater-Harvesting-Management-System/

> **Note:** This is a prototype running in demo mode. Sensor readings are simulated, not from real hardware.

## Features

- **Overview:** water stored, today's collection, water used and tank capacity
- **Live monitoring (simulated):** rain sensor, water level, flow rate and filter status
- **Collection calculator:** estimates how much rainwater can be harvested
- **Filtration:** filter condition and maintenance tracking
- **Storage:** set tank capacity and current water level
- **Water usage:** record use for gardening, cleaning, flushing and more
- **Analytics:** collection trends with CSV export
- **Alerts and settings:** system notifications and reset option

## How it works

Rainfall → Roof → First Flush → Filter → Storage

The calculator uses:

```text
Harvestable water (L) = Rainfall (mm) × Roof area (m²) × Runoff coefficient
```

## Run it

Open the live demo link. No login needed.

To run it on your computer, download or clone this repository and open `index.html` in a browser.

## Data

The dashboard saves data in your browser's local storage, so it stays on your device.

## Future scope

- Connect an ESP32, rain sensor and ultrasonic water-level sensor
- Replace simulated readings with real sensor data
- Add smart water-saving recommendations

## Author

[thanushka13](https://github.com/thanushka13)
