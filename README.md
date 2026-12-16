# 🏠 Smart Room – IoT Applications (KIB-IOTA / PIB-IOTA)

A model seminar room that senses **light, people, air and heat**, and controls itself to save energy.
It keeps the light at about 500 lux, turns on fresh air when CO₂ is high, and avoids wasted heating.

> **The room measures, the server thinks, the dashboard shows, and energy is saved.**

## 👥 Team
| Name |     | Role |
|------|--------|------|
| Mera Hani Aljbour | @[username] | Hardware & model room |
| Mohammad Dasan | @[username] | Firmware (Heltec boards, LoRa, sensors) |
| Sasha Shapsough | @[username] | Server & logic (Docker, MQTT, Node-RED) |
| Hussein Abdulraheem | @Hussein-Abdulraheem | Frontend & documentation |

One lead per area. Everyone helps during integration.

## 🧠 Architecture
- **Node B (climate)**: battery powered, deep sleep. Sensors: SCD41 (CO₂), BME688, and a reed switch for the window. Sends data to Node A over **LoRa (868 MHz)**.
- **Node A (gateway)**: USB powered. Sensors: TSL2591, PIR, LD2410C radar, 2× VL53L0X, DS18B20, INA219. Drives the RGB LEDs, heating film, fan and servo blind. Forwards all data over **WiFi + MQTT**.
- **Server (Docker VM)**: Mosquitto, Node-RED, InfluxDB, PostgreSQL, Grafana.

## 📁 Repository structure
