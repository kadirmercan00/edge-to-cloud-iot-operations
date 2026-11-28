# Wearable Smart Badge — Hardware Design & PCB Architecture

This document outlines the schematic blocks, component choices, and PCB layout guidelines for the **Wearable Industrial Task Card**, designed in **Altium Designer** with a matching mechanical enclosure in **CATIA V5**.

<div align="center">
  <table>
    <tr>
      <td><img src="images/smart_badge_3d_render.jpg" alt="Wearable Smart Badge 3D PCB Render" width="400" /></td>
      <td><img src="images/smart_badge_hardware.png" alt="Wearable Smart Badge Assembled PCB" width="400" /></td>
    </tr>
  </table>
  <p><em>Custom PCB: ESP32-WROOM-32E + 1.8" ST7735 SPI TFT + ST LIS2DH12 3-Axis IMU + Tactile Keys + USB-C Li-Po Management</em></p>
</div>

---

## 1. Electrical Architecture & Schematic Blocks

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                            POWER & BATTERY BLOCK                             │
│  [USB-C In] ──► [ESD Diodes] ──► [TP4056 Charger] ──► [3.7V Li-Po Battery]   │
│                                           │                                  │
│                                           ▼                                  │
│                         [ME6211 3.3V LDO (500mA, Low Iq)]                    │
└──────────────────────────────────────┬───────────────────────────────────────┘
                                       │ VCC_3V3
                                       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                           COMPUTE & WIRELESS CORE                            │
│                         [ESP32-WROOM-32E 16MB Flash]                         │
│                    Dual-Core Xtensa @ 240MHz / 2.4GHz Wi-Fi + BLE            │
└──────────────┬───────────────────────┬───────────────────────────────┬───────┘
               │ I2C Bus               │ SPI Bus                       │ GPIO
               ▼                       ▼                               ▼
┌─────────────────────────┐ ┌─────────────────────────┐ ┌──────────────────────┐
│       SENSORS           │ │      OPERATOR HMI       │ │  TACTILE & FEEDBACK  │
│ • ST LIS2DH12 3-Axis IMU│ │ • 1.8" ST7735 SPI TFT   │ │ • 4x Tactile Push    │
│   (Motion / Orientation)│ │   (128x160, 16-bit RGB) │ │   Buttons (Debounced)│
│ • NimBLE Beacon RSSI    │ │ • 2x WS2812B RGB LEDs   │ │ • ERM Haptic Motor   │
│   (Indoor Proximity)    │ │   (Status Feedback)     │ │ • Piezo Alert Buzzer │
└─────────────────────────┘ └─────────────────────────┘ └──────────────────────┘
```

---

## 2. Subsystem Engineering

### A. Power & Battery Management
- **Primary Source:** Rechargeable 3.7V Lithium-Polymer (Li-Po) battery with integrated protection.
- **Charging IC:** TP4056 linear charger configured with thermal/current limiting over USB-C.
- **System Voltage Regulation:** ME6211 low-dropout (LDO) regulator supplying $3.3\,\text{V}$ digital logic power with power gating for the TFT backlight/rail.
- **Battery Monitoring:** High-impedance resistive divider fed into ESP32 ADC (`GPIO36 / ADC1_CH0`) to monitor discharge levels.

### B. Motion & Orientation Sensing (`LIS2DH12`)
- **IMU:** STMicroelectronics **LIS2DH12** low-power 3-axis accelerometer mounted onboard.
- **Interface:** I2C bus on `GPIO21` (SDA) and `GPIO22` (SCL).
- **Interrupts:** Dedicated interrupt routing (`INT1` / `INT2`) for motion activity detection and wake-up events.

### C. Display & Operator Controls (`ST7735` SPI)
- **Display:** 1.8" TFT Color LCD (ST7735 controller, $128 \times 160$ pixels).
- **Pin Map:**
  - `TFT_CS`: GPIO5
  - `TFT_DC`: GPIO4
  - `TFT_RST`: GPIO16
  - `TFT_MOSI`: GPIO23
  - `TFT_SCLK`: GPIO18
  - `TFT_BL`: GPIO17
- **Input Buttons:** 4 tactile momentary push buttons with software debounce (`UP: GPIO13`, `DOWN: GPIO14`, `ENTER: GPIO27`, `CANCEL: GPIO26`).

---

## 3. PCB Layout & Manufacturing Guidelines (DFM/DFA)

- **Mechanical Fit:** Compact wearable form factor aligned with custom **CATIA V5** enclosure bosses and button cutouts.
- **RF Antenna Keep-Out:** Dedicated ground clearance area beneath the ESP32 on-board PCB trace antenna across all copper layers.
- **Decoupling Strategy:** $100\,\text{nF}$ ceramic X7R capacitors placed directly next to IC power pins, paired with bulk decoupling on the $3.3\,\text{V}$ rail.
- **Trace Geometry:** Signal traces routed at $0.2\,\text{mm}$ width/clearance, while $3.3\,\text{V}$ and battery power traces are widened ($0.6 - 1.0\,\text{mm}$) to handle 2.4 GHz Wi-Fi/BLE TX current spikes cleanly.
