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
# STM32 CAN Asset Tracker - Components List

## 1. Main Microcontroller
- STM32F7 / STM32H7 (or STM32F4 for a budget version)
  - Features: Cortex-M7, built-in CAN, UART/SPI/I2C, sufficient memory

## 2. CAN Module (if MCU lacks built-in CAN)
- MCP2515 CAN Controller
- SN65HVD230 CAN Transceiver

## 3. GPS Module
- u-blox NEO-M9N or NEO-M8N
  - Provides: Latitude, Longitude, Altitude, Speed, Heading

## 4. Data Storage
- SD Card Module (SPI interface)

## 5. Display
- Budget: OLED 0.96" or 1.3" (I2C or SPI)
- Professional: TFT 2.4" – 3.5" (SPI)
- Optional: ePaper for low power

## 6. Internet Connectivity (Optional for Cloud)
- ESP32 as Wi-Fi bridge for MQTT / Cloud

## 7. Additional Components
- Buzzer for alerts
- LED for status indication
- Breadboard or custom PCB
- OBD-II Cable / Connector for vehicle CAN

## 8. Power Supply
- Li-Ion Battery 3.7V + Charging Module
- Or Vehicle Power with 5V / 3.3V Voltage Regulator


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
