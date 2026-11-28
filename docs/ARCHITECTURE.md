# System Architecture & Data Flow

This document details the multi-tier engineering architecture of the **Edge-to-Cloud IoT Operations Platform**.

---

## 1. End-to-End Topology

```mermaid
flowchart TD
    subgraph EdgeLayer ["Field Edge Devices"]
        A["BLE Beacons & ToF/Dispenser Nodes"] -->|"BLE Advertisements"| B["ESP32 Gateway Node"]
        C["Field Asset Unit"]
        D["Staff Task Card"] -->|"BLE Proximity & RSSI"| C
    end

    subgraph TransportLayer ["Network & Security"]
        B -->|"MQTTS / TLS 1.2 (Port 8883)"| E["AWS IoT Core Broker"]
        C -->|"MQTTS / TLS 1.2 X.509 Auth"| E
        D -->|"MQTTS / TLS 1.2 X.509 Auth"| E
    end

    subgraph CloudLayer ["Serverless Processing"]
        E -->|"IoT SQL Rules"| F["Event Normalizer Lambda"]
        F -->|"Time-Series Ingestion"| G[("Amazon DynamoDB")]
        F -->|"Threshold Alerts"| H["Notification & Alert Routing"]
    end

    subgraph OperationsInterface ["Operations Interface"]
        G -->|"REST / Polling API"| J["Amazon API Gateway"]
        J -->|"JSON Feeds"| K["Operations Dashboard & Fleet Monitor"]
    end
```

---

## 2. Component Breakdown

### A. Edge Layer (Embedded C/C++ / ESP32)
- **Anchor & Dispenser Units:** Fixed field telemetry nodes monitoring consumable levels via Time-of-Flight (`VL53L0X`) distance sensing and motor-cycle / lid-state signals using rule-based threshold algorithms.
- **Wearable Task Cards:** Custom Altium Designer PCB (`ESP32-WROOM-32E`, `ST7735` SPI TFT, `ST LIS2DH12` IMU, 4 buttons) running a non-blocking Finite State Machine (`millis()`), task queue, and TFT power gating.
- **BLE Gateways:** `NimBLE` scanners filtering beacon/node advertisements and forwarding validated JSON telemetry frames over MQTT.

### B. Transport & Authentication
- **Mutual TLS (mTLS):** Per-device X.509 client certificates loaded via provisioning helpers.
- **Offline Buffering & OTA:** Critical state events are retained during connectivity drops, and devices support remote HTTPS OTA firmware recovery.

### C. Serverless Cloud Pipeline (Python / AWS)
- **AWS IoT Rules Engine:** Topic-based SQL routing directing incoming device messages to serverless handlers.
- **Normalizer Lambda:** Validates, normalizes, and deduplicates edge payloads before persistence.
- **DynamoDB Storage:** Partitioned by `asset_id` / `device_id` with composite sort keys (`timestamp`) for fast fleet status queries and operations dashboard feeds.
