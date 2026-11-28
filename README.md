<div align="center">

# Edge-to-Cloud Industrial IoT Operations Platform

**Custom Altium Wearable Task Card PCB, ESP32 Non-Blocking FSM Firmware, NimBLE Proximity Check & AWS IoT Core Telemetry Pipeline**

<br/>

<table>
  <tr>
    <td align="center"><img src="hardware/wearable-smart-badge/images/smart_badge_3d_render.jpg" alt="Wearable Smart Card 3D Altium PCB Render" width="420" /></td>
    <td align="center"><img src="hardware/wearable-smart-badge/images/smart_badge_hardware.png" alt="Assembled Wearable Smart Card PCB with TFT Display" width="420" /></td>
  </tr>
  <tr>
    <td align="center"><em>Altium Designer 3D PCB Layout (ESP32-WROOM-32E, ST LIS2DH12 IMU, USB-C Li-Po, Buzzer)</em></td>
    <td align="center"><em>Assembled &amp; Bench-Tested Hardware with 1.8" SPI TFT &amp; Tactile UI</em></td>
  </tr>
</table>

<br/>

[![Hardware: Altium Designer](https://img.shields.io/badge/Hardware-Altium_Designer_PCB-178600?logo=altiumdesigner&logoColor=white)](hardware/wearable-smart-badge/HARDWARE_DESIGN.md)
[![Firmware: PlatformIO](https://img.shields.io/badge/PlatformIO-ESP32-E65C00?logo=platformio&logoColor=white)](https://platformio.org/)
[![Cloud: AWS IoT Core](https://img.shields.io/badge/AWS-IoT%20Core%20%7C%20Lambda%20%7C%20DynamoDB-FF9900?logo=amazon-aws&logoColor=white)](https://aws.amazon.com/)
[![Embedded C++](https://img.shields.io/badge/Firmware-Embedded_C%2B%2B-00599C?logo=c%2B%2B&logoColor=white)](https://isocpp.org/)
[![Security: TLS 1.2 mTLS](https://img.shields.io/badge/Security-TLS_1.2_%2F_X.509-2ea44f)](docs/PROTOCOL.md)
[![License: Proprietary Showcase](https://img.shields.io/badge/License-Proprietary_Showcase-red.svg)](LICENSE)

[Hardware Design](hardware/wearable-smart-badge/HARDWARE_DESIGN.md) • [Architecture](docs/ARCHITECTURE.md) • [Protocol Spec](docs/PROTOCOL.md) • [Dashboard](dashboard/) • [Firmware](firmware/) • [Tools](tools/)

</div>

---

## Executive Summary

This repository documents the architecture of an end-to-end **Industrial IoT & Field Operations Platform** built from custom PCB design up to AWS serverless ingestion and fleet operations. The system was designed to coordinate field consumables monitoring and wearable technician task dispatch across **180+ connected field devices**:

1. **Custom Wearable Task Card PCB (Altium Designer):** Compact handheld/wearable board integrating `ESP32-WROOM-32E`, `ST7735` 1.8" SPI TFT display, `ST LIS2DH12` 3-axis accelerometer, 4 debounced tactile keys, WS2812B/haptic/buzzer feedback, USB-C Li-Po charging, and **CATIA V5** mechanical enclosure integration.
2. **Non-Blocking Embedded Firmware:** Event-driven **Finite State Machine (`enum CardState` + `millis()`)** managing a `std::vector` task pool, offline critical-event buffering, **NimBLE** background beacon RSSI hysteresis scanning for on-site location verification, **mTLS 1.2 (X.509)** MQTT messaging, and HTTP/HTTPS **OTA** firmware updates.
3. **Rule-Based Consumable & Dispenser Logic:** Integrates Time-of-Flight (`VL53L0X`) distance sensing and reverse-engineered motorized dispenser signals (lid state + motor cycle/runtime estimation) into structured telemetry alerts.
4. **AWS Serverless Cloud & Fleet Tooling:** Ingests device events via **AWS IoT Core** Topic Rules → **AWS Lambda** normalization → **Amazon DynamoDB**, paired with a web operations portal and fleet supervision utilities.

---

## System Architecture: Hardware to Cloud

```mermaid
flowchart LR
    subgraph Hardware ["Custom Hardware & Field Nodes"]
        HW1["Wearable Task Card PCB<br/>(Altium + CATIA V5 Enclosure)"]
        HW2["Anchor Telemetry Nodes<br/>(ToF & Dispenser Sensing)"]
        HW3["BLE Edge Gateways"]
    end

    subgraph Edge ["Non-Blocking ESP32 Firmware"]
        FW1["Smart Card FSM:<br/>TFT UI + LIS2DH12 + NimBLE RSSI"]
        FW2["Field Node:<br/>Rule-Based Level & Motor Telemetry"]
        FW3["Gateway:<br/>NimBLE Scan + MQTT Buffer"]
    end

    subgraph Security ["Encrypted Transport"]
        FW1 -->|"MQTT / TLS 1.2 X.509 (8883)"| AWS_IOT["AWS IoT Core Broker"]
        FW2 -->|"MQTT / TLS 1.2 X.509 (8883)"| AWS_IOT
        FW3 -->|"MQTT / TLS 1.2 X.509 (8883)"| AWS_IOT
    end

    subgraph Cloud ["AWS Serverless Pipeline"]
        AWS_IOT -->|"Topic Rules"| LAMBDA["Event Normalizer Lambda"]
        LAMBDA --> DYNAMO[("Amazon DynamoDB")]
    end

    subgraph UI ["Operations & Fleet Management"]
        DYNAMO --> DASH["Web Operations Dashboard"]
        DYNAMO --> OTA["Fleet Health & OTA Supervision"]
    end

    HW1 -.-> FW1
    HW2 -.-> FW2
    HW3 -.-> FW3
```

---

## Engineering Tech Stack

| Layer | Technical Scope | Tools & Stack |
|---|---|---|
| **Hardware & CAD** | Multi-layer PCB layout, USB-C Li-Po power, `ST LIS2DH12` IMU, `ST7735` SPI TFT, enclosure modeling | **Altium Designer, CATIA V5, Gerber/STEP** |
| **Edge Firmware** | Non-blocking FSM, `std::vector` task pool, NimBLE RSSI hysteresis, hardware mTLS, OTA | **Embedded C/C++, ESP32, PlatformIO** |
| **Cloud & Serverless** | AWS IoT Core rules engine, payload normalization, DynamoDB single-table persistence | **Python, AWS IoT Core, Lambda, DynamoDB, S3** |
| **Operations UI** | Task dispatching, sensor alerts, technician timeline, asset health status | **HTML5, JavaScript (ES6+), CSS3** |
| **Diagnostics** | Synthetic MQTT simulator, UART JSON debugger, analytics exporter | **Python, PlatformIO, Shell** |

---

## Repository Structure

```
edge-to-cloud-iot-operations/
├── hardware/
│   └── wearable-smart-badge/
│       ├── images/
│       │   ├── smart_badge_3d_render.jpg      # Altium Designer 3D PCB render
│       │   └── smart_badge_hardware.png       # Assembled physical PCB with TFT
│       └── HARDWARE_DESIGN.md                 # Schematic blocks, pinout & DFM notes
│
├── firmware/
│   ├── smart-card/                            # Wearable Task Card FSM & NimBLE firmware
│   ├── anchor-unit/                           # Field telemetry node (mTLS & sensing)
│   ├── ble-tof-gateway/                       # BLE / ToF aggregator gateway
│   └── provisioning/                          # Provisioning & OTA bootstrap helpers
│
├── cloud/
│   ├── lambda/                                # Event normalizer & unit tests
│   ├── iot-rules/                             # AWS IoT Core SQL rule definitions
│   └── infrastructure/                        # DynamoDB table schema
│
├── dashboard/                                 # Web Operations Portal (HTML/CSS/JS)
├── tools/                                     # MQTT simulator, UART debugger & exporter
├── scripts/                                   # Environment setup & OTA deploy helpers
└── docs/
    ├── ARCHITECTURE.md                        # System topology & state flow
    └── PROTOCOL.md                            # MQTT topic taxonomy & payloads
```

---

## Key Engineering Highlights

### 1. Non-Blocking FSM & Offline Resilience
- Firmware under [`firmware/smart-card/`](firmware/smart-card/) runs a deterministic non-blocking state loop (`BOOT → WIFI_CONNECTING → MQTT_CONNECTING → IDLE → TASK_RECEIVED → TASK_ACCEPTED → EN_ROUTE → ARRIVAL_SCAN → ON_SITE → TASK_COMPLETE`).
- Maintains a dynamic task queue (`std::vector<Task>`) and buffers critical state transitions locally during transient Wi-Fi dropouts.
- Gates TFT power (`TFT_POWER`) and peripheral feedback (`WS2812B`, vibration motor, buzzer) to optimize portable Li-Po runtime.

### 2. BLE Proximity Verification & Field Fleet Reliability
- Uses `NimBLE` active beacon scanning with RSSI hysteresis thresholds to confirm technician arrival at the target station before allowing task completion.
- Field architecture supports bulk remote **OTA updates** and online/offline heartbeat diagnostics across **180+ deployed units**.

### 3. Mutual TLS Cloud Ingestion
- Devices authenticate directly to **AWS IoT Core** over port `8883` using per-device **X.509 certificates** and TLS 1.2, without hardcoded plaintext credentials in firmware.

---

## Quick Start

### 1. Simulate Field Telemetry
```bash
python tools/mqtt_simulator.py --devices 5 --interval 2.0
```

### 2. Run Cloud Normalizer Unit Tests
```bash
pytest cloud/lambda/tests/
```

### 3. Build Smart Card Firmware
```bash
cd firmware/smart-card
pio run
```

---

## License & Attribution

This project is licensed under the **Proprietary Source-Available Showcase License** — see the [LICENSE](LICENSE) file for details.  
*Published strictly for technical architecture evaluation and engineering review; unauthorized commercial deployment or hardware reproduction is prohibited.*

Developed by **[Kadir Mercan](https://www.linkedin.com/in/kadir-mercan-/)**  
*Mechatronics Engineer | Embedded Systems, Multi-Layer PCB Design & Industrial IoT* • [kadirmercan5@gmail.com](mailto:kadirmercan5@gmail.com)
