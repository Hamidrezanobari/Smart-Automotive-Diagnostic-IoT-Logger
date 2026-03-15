# Smart Automotive Diagnostic & IoT Logger

## Overview
A professional embedded system that reads OBD-II vehicle data using **STM32**, processes it, and sends it via **ESP32** to a mobile app or server, with live display on OLED/LCD. Designed for automotive diagnostics, predictive maintenance, and IoT integration.

---

## Features
- Real-time vehicle data: RPM, engine temperature, oil pressure, battery voltage, DTC codes.
- Auxiliary sensors: DHT11 (temperature), MQ gas sensor, optional motion/vibration sensor.
- STM32 handles data processing; ESP32 handles wireless transmission (Wi-Fi / Bluetooth).
- Live display on OLED/LCD.
- Predictive maintenance alerts and warnings.
- Data logging on SD card or database.
- Modular PCB design for professional and scalable implementation.
- Optional OTA firmware updates for STM32 & ESP32.
- Dashboard (web or mobile) for visualization.

---

## Hardware
- **STM32 Board**: STM32F103 / STM32F4 series.
- **ESP32 Board**: for Wi-Fi/Bluetooth communication.
- **Display**: OLED or LCD.
- **Sensors**: DHT11, MQ gas sensor, optional motion/vibration sensor.
- **CAN Interface**: MCP2515 module or ELM327 cable for OBD-II.
- **Extras**: Buzzer, LED, resistors, wiring.
- **Optional**: GPS module for location logging.

---

## Wiring & PCB
- STM32 connects to OBD-II and sensors.
- STM32 → ESP32 via UART or SPI.
- Modular PCB design recommended for clean professional look.
- All connections documented in schematic diagrams.

---

## Software Workflow

### STM32 Firmware
- Initialize OBD-II communication (CAN Bus / K-Line).
- Read vehicle parameters and DTC codes.
- Preprocess data and package into JSON/struct.
- Send data to ESP32.

### ESP32 Firmware
- Receive data from STM32.
- Send data to server or mobile app (MQTT / HTTP POST).
- Display live values on OLED/LCD.
- Trigger alerts for critical conditions (temperature, oil pressure, etc.).

### Data Logging & Analysis
- Store historical data on SD card or database.
- Analyze trends for predictive maintenance.
- Optional: Log GPS location for mobile asset tracking.

---

## Professional Enhancements
- Modular PCB design for clean assembly.
- OTA firmware update capability.
- Web or mobile dashboard for real-time monitoring.
- Full documentation including wiring, schematics, and demo video.

---

## Roadmap
1. Setup STM32 & ESP32 development environments.
2. Test reading OBD-II data on STM32.
3. Setup UART/SPI communication STM32 → ESP32.
4. Display data on OLED/LCD.
5. Implement wireless transmission to server/app.
6. Add data logging and predictive alerts.
7. Finalize PCB design and assembly.
8. Document project: code, schematic, demo video, README.

---

## Outcome
- Demonstrates **Embedded Systems + Automotive Electronics + IoT** skills.
- Professional, working device suitable for job interviews.
- Strong portfolio for automotive and industrial electronics roles in Australia.
