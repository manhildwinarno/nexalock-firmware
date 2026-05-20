# NexaLock — Smart Door Lock Firmware

[![Hardware](https://img.shields.io/badge/Hardware-ESP32%20NodeMCU-E7352C?style=flat-square&logo=espressif&logoColor=white)](https://www.espressif.com/)
[![Framework](https://img.shields.io/badge/Framework-Arduino%20IDE%202.x-00979D?style=flat-square&logo=arduino&logoColor=white)](https://www.arduino.cc/)
[![Database](https://img.shields.io/badge/Firebase-RTDB%20%26%20Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![OTA](https://img.shields.io/badge/OTA-GitHub%20Releases-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/)
[![License](https://img.shields.io/badge/License-MIT-22c55e?style=flat-square)](LICENSE)

**NexaLock** is an IoT-based Smart Door Lock ecosystem that integrates physical sensors, dynamic RFID authentication, cloud reverse-proxy, and real-time Flutter mobile control.

This repository contains the **ESP32 firmware**, engineered with a focus on security (*credential decoupling*), local reliability (*fail-safe offline mode*), and remote updates (*Over-The-Air*).

---

## Table of Contents

- [Features](#-features)
- [Hardware Specifications](#-hardware-specifications)
- [Software & Libraries](#-software--libraries)
- [Installation](#-installation)
- [First-Time Setup (Wi-Fi Provisioning)](#-first-time-setup-wi-fi-provisioning)
- [OTA Firmware Updates](#-ota-firmware-updates)
- [License](#-license)

---

## ✨ Features

| Feature | Description |
| :--- | :--- |
| **Zero-Hardcode Config** | Wi-Fi credentials and Firebase secrets are never stored in source code. Provisioned securely via a local Captive Portal on first boot using `WiFiManager` + `LittleFS`. |
| **Dynamic RFID Whitelist** | Card validation is performed in real-time against Firebase RTDB (`rfid/allowed_cards`). Add or revoke cards instantly from the mobile app — no reflashing required. |
| **Dual-Channel Firebase** | Separate stream objects for fast RTDB command reads (`fbdoRTDB`) and structured Firestore history writes (`fbdoFS`), with strict SSL buffer limits to prevent RAM leaks. |
| **Fail-Safe Offline Mode** | On internet loss, the device detects NTP sync timeout within 5 seconds and seamlessly switches to offline mode. The physical Master Card (local UID) always grants access. |
| **Hardware Telemetry** | Broadcasts a heartbeat every 20 seconds containing raw Wi-Fi signal strength (`WiFi.RSSI()`) and battery status to the Flutter dashboard. |
| **OTA via GitHub Releases** | Self-updating firmware. Point a Firebase RTDB flag to a `.bin` asset URL and the device downloads, flashes, and reboots itself automatically. |

---

## 🛠 Hardware Specifications

### Bill of Materials

| # | Component | Specification |
| :---: | :--- | :--- |
| 1 | Microcontroller | ESP32 Devkit V1 (30-Pin) |
| 2 | RFID Reader | MFRC522 (SPI Interface) |
| 3 | Electronic Switch | 5V/12V Relay Module (Active LOW) |
| 4 | Display | LCD 16×2 with I2C Driver PCF8574 |
| 5 | Audio Indicator | 12V Buzzer (via Transistor/Relay Channel 2) |

### Pin Mapping

| Component | Module Pin | ESP32 GPIO | Signal Type |
| :--- | :--- | :---: | :--- |
| **MFRC522 (RFID)** | SDA (SS) | `5` | SPI |
| | SCK | `18` | SPI Clock |
| | MOSI | `23` | SPI Data |
| | MISO | `19` | SPI Data |
| | RST | `4` | SPI Reset |
| **Relay (Solenoid Lock)** | IN / Control | `32` | Digital Output (Active LOW) |
| **Buzzer 12V** | Control / Gate | `27` | Digital Output (Active HIGH) |
| **LCD 16×2 (I2C)** | SDA | `21` | I2C Data |
| | SCL | `22` | I2C Clock |

---

## 📦 Software & Libraries

**Requirements:** Arduino IDE 2.x or PlatformIO, with the **ESP32 board package by Espressif Systems** installed.

Install the following libraries via **Library Manager** (`Sketch > Include Library > Manage Libraries`):

| Library | Author | Version |
| :--- | :--- | :--- |
| Firebase ESP32 Client | Mobizt | Latest |
| WiFiManager | tzapu | ≥ 2.0.x |
| ArduinoJson | Benoit Blanchon | 6.x or 7.x |
| MFRC522 | githubcommunity | Latest |
| LiquidCrystal I2C | Frank de Brabander | Latest |

---

## 🚀 Installation

**1. Clone or download this repository**

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
```

**2. Open in Arduino IDE**

Open the `.ino` file in your Arduino IDE workspace.

**3. Configure Partition Scheme** ⚠️

> This step is **mandatory**. The combined footprint of Firebase, WiFiManager, and SSL libraries is large.

Navigate to: `Tools > Partition Scheme`

Select one of:
- `Minimal SPIFFS (Large APPS with OTA)` ← Recommended
- `Huge APP`

**4. Upload**

Connect your ESP32 via USB, select the correct port under `Tools > Port`, then click **Upload**.

---

## 📱 First-Time Setup (Wi-Fi Provisioning)

On first boot, the device detects an empty config and enters **provisioning mode** automatically.

```
┌─────────────────────────────────────────────────────┐
│  1. Power on ESP32                                  │
│     └─▶ Broadcasts Wi-Fi: "NexaLock_Setup"          │
│                                                     │
│  2. Connect your phone to "NexaLock_Setup"          │
│     └─▶ Captive Portal opens automatically          │
│         (or navigate to <captive-portal-ip>)        │
│                                                     │
│  3. Fill in the configuration form:                 │
│     ├─ Wi-Fi SSID & Password                        │
│     ├─ Firebase API Key                             │
│     ├─ Firebase RTDB URL (no https://, no /)        │
│     ├─ Firebase Project ID                          │
│     └─ Admin Email & Password                       │
│                                                     │
│  4. Click Save                                      │
│     └─▶ Config saved to config.json (LittleFS)      │
│         Device restarts and begins normal operation │
└─────────────────────────────────────────────────────┘
```

> **RTDB URL Format**
> 
> ✅ Correct: `your-project-id-default-rtdb.asia-southeast1.firebasedatabase.app`  
> ❌ Wrong: `https://your-project-id-default-rtdb.asia-southeast1.firebasedatabase.app/`

---

## 🔄 OTA Firmware Updates

NexaLock supports fully automated background firmware updates sourced from GitHub Releases.

**Step 1 — Build the binary**

```
Arduino IDE → Sketch → Export Compiled Binary
```

**Step 2 — Create a GitHub Release**

1. Go to your repository → **Releases** → **Create a new release**
2. Set a version tag (e.g., `v1.0.1`)
3. Attach the compiled `.bin` file to the **Assets** section
4. Copy the direct download URL of the `.bin` asset

**Step 3 — Trigger the OTA via Firebase RTDB**

Update the following nodes in your Firebase Realtime Database:

```
ota/
├── firmware_url      →  "<PASTE_DIRECT_BIN_URL_HERE>"
└── update_available  →  true
```

**Step 4 — Automatic update flow**

The device polls for changes every 2 seconds. Once `update_available: true` is detected:

```
Detect flag → Display "Updating..." on LCD
           → Download .bin from GitHub
           → Self-flash new firmware
           → Reset flag to false in RTDB
           → Reboot with new firmware
```

---

## 📄 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

All integration development rights are held by the **NexaLock IoT Development Team**.
