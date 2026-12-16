# 🏠 Smart Room – IoT Applications (KIB-IOTA / PIB-IOTA)

A model seminar room that senses **light, people, air and heat**, and controls itself to save energy.
It keeps the light at about 500 lux, turns on fresh air when CO₂ is high, and avoids wasted heating.

> **The room measures, the server thinks, the dashboard shows, and energy is saved.**

## 👥 Team
| Name |     | Role |
|------|--------|------|
| Mera Hani Aljbour |  | Hardware & model room |
| Mohammad Dasan |  | Firmware (Heltec boards, LoRa, sensors) |
| Sasha Shapsough |  | Server & logic (Docker, MQTT, Node-RED) |
| Hussein Abdulraheem |  | Frontend & documentation |

One lead per area. Everyone helps during integration.

## 🧠 Architecture
- **Node B (climate)**: battery powered, deep sleep. Sensors: SCD41 (CO₂), BME688, and a reed switch for the window. Sends data to Node A over **LoRa (868 MHz)**.
- **Node A (gateway)**: USB powered. Sensors: TSL2591, PIR, LD2410C radar, 2× VL53L0X, DS18B20, INA219. Drives the RGB LEDs, heating film, fan and servo blind. Forwards all data over **WiFi + MQTT**.
- **Server (Docker VM)**: Mosquitto, Node-RED, InfluxDB, PostgreSQL, Grafana.

## 🗓️ Milestones
- [ ] Tools set up and "Hello" shown on all 3 boards
- [ ] LoRa ping from board 01 to board 06
- [ ] Node A sensors and actuators working
- [ ] Node B sending over LoRa with deep sleep
- [ ] Server running with data in InfluxDB
- [ ] Node-RED logic (modes: Lecture, Presentation, Away, Night)
- [ ] Dashboard and Grafana charts
- [ ] Tests, energy measurement, documentation
- [ ] Final presentation (week of 1 February, to be confirmed)

## 🤝 How we work
1. Every task is an **Issue**, assigned to its owner.
2. Work on a branch: `feature/<area>-<short-description>` (e.g. `feature/firmware-lora-ping`).
3. Open a **Pull Request**. At least **one teammate reviews** it before merging into `main`.
4. Weekly meeting on **Wednesday**. Notes go in `docs/meetings/`.
5. Everyone documents their own part.

## ⚠️ Safety rules
- Low voltage only (5 V / 3.3 V). No mains power.
- Never transmit over LoRa without the antenna connected.
- Heating film only with the DS18B20 cut-off (~50 °C). Never leave it unattended.
- LEDs, servo, fan and heating run from the 5 V supply, never from an ESP32 pin.
- All parts belong to the EmRoLab. Store them in the ESD box and return everything.
