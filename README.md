# 🏠 Smart Home Control System — ESP32 + KMESmart / CADIO

[![Platform](https://img.shields.io/badge/Platform-ESP32--WROOM--32-blue)](https://www.espressif.com/)
[![KMESmart](https://img.shields.io/badge/Firmware-KMESmart-orange)](https://kmesmart.com)
[![CADIO](https://img.shields.io/badge/Firmware-CADIO-green)](https://egycad.com/cadio/)
[![License](https://img.shields.io/badge/License-MIT-lightgrey)](LICENSE)

A complete smart home automation system built on **ESP32-WROOM-32**, supporting **two independent platforms**:

| Platform | Website | App | Flash Tool |
|----------|---------|-----|-----------|
| **KMESmart** | [kmesmart.com](https://kmesmart.com) | KME Smart (iOS/Android) | [KMEConfig Windows](https://kmesmart.com/kmeconfig.html) |
| **CADIO** | [egycad.com/cadio](https://egycad.com/cadio/) | CADIO Home Automation (iOS/Android) | [CADIO Flasher Android](https://egycad.com/cadio/downloads/) or ESP Flash Tool PC |

Both platforms use **pre-compiled binary firmware** — no programming required. Configure via GUI and control via smartphone app.

---

## 📋 Table of Contents

- [Platform Comparison](#-platform-comparison)
- [Features](#-features)
- [Hardware Required](#-hardware-required)
- [GPIO Pin Mapping](#-gpio-pin-mapping)
- [Wiring Guide](#-wiring-guide)
- [KMESmart Setup](#-kmesmart-setup)
- [CADIO Setup](#-cadio-setup)
- [Troubleshooting](#-troubleshooting)
- [Future Expansion](#-future-expansion)

---

## ⚖️ Platform Comparison

| Feature | KMESmart | CADIO |
|---------|----------|-------|
| Supported chips | ESP32, ESP32-S3, ESP32-C3, ESP8266 | ESP32, ESP8266, ESP32-S2, ESP32-S3, ESP32-C3 |
| Flash tool PC | KMEConfig (Windows, 1 file) | ESP Flash Download Tool (4 binary files) |
| Flash tool Mobile | — | CADIO Flasher (Android OTG, 1-click) |
| App | iOS + Android | iOS + Android |
| License | Free | Free trial 500hrs → $7.99 USD permanent/device |
| Local control | ✅ | ✅ |
| Cloud control | ✅ | ✅ |
| Google Home | ✅ | ✅ |
| Amazon Alexa | ✅ | ✅ |
| Home Assistant | ❌ | ✅ CADIO API |
| IFTTT | ✅ | — |
| HomeBridge | ✅ | — |
| IR Hub | ✅ Full support | Limited |
| RGB WS2812B | ✅ | ✅ |
| GitHub / Library | [KMESmart/KMESerial](https://github.com/KMESmart/KMESerial) | [egycad.com/cadio/docs](https://egycad.com/cadio/docs/discover-cadio/) |

> **Choose KMESmart** if you need IR Hub, HomeBridge, IFTTT.  
> **Choose CADIO** if you need Home Assistant, prefer Android OTG flashing, or want automatic firmware updates.

---

## ✨ Features

| Feature | KMESmart | CADIO |
|---------|----------|-------|
| 4-channel relay (fan + 3 lights) | ✅ | ✅ |
| Physical push button (×4) | ✅ | ✅ |
| DHT11 temp & humidity | ✅ | ✅ |
| IR Hub (TV, AC remote) | ✅ | Limited |
| WS2812B RGB LED | ✅ | ✅ |
| WiFi status LED | ✅ | ✅ |
| Dimmer PWM | ✅ | ✅ |
| RF433 remote | ✅ | ✅ |
| Scheduler / automation | ✅ | ✅ |
| Backup power 18650 | ✅ (external) | ✅ (external) |

---

## 🛒 Hardware Required

| # | Component | Model | Qty |
|---|-----------|-------|-----|
| 1 | ESP32 Dev Board | WROOM-32 · 38-pin · CP2102 | 1–2 |
| 2 | 2-Channel Relay Module | Tongling JQC-3FF-S-Z · 5VDC | 2 |
| 3 | DHT11 Sensor | PCB Module 3-pin (pull-up built-in) | 1 |
| 4 | IR Transmitter | PCB Module GND/VCC/DAT (resistor built-in) | 1 |
| 5 | IR Receiver | CHQ1838 / VS1838B · 38kHz | 1 |
| 6 | RGB LED Strip | WS2812B · 5V | 1 |
| 7 | Push Buttons | Momentary NO | 4 |
| 8 | Capacitor | 47µF electrolytic (for CHQ1838) | 1 |
| 9 | Resistor | 300Ω (WS2812B DIN line) | 1 |
| 10 | WiFi LED | 3mm/5mm + 220Ω resistor | 1 |
| 11 | Power Supply | 5V DC adapter ≥1A | 1 |
| 12 | TP4056A | Li-ion charger + protection *(backup)* | 1 |
| 13 | 18650 Battery | 3.7V Li-ion *(backup)* | 1 |
| 14 | Boost Module | 3.7V→5V DC-DC *(backup, solder 5V pad first)* | 1 |

---

## 📌 GPIO Pin Mapping

> ⚠️ **CRITICAL — ESP32-WROOM-32 forbidden GPIOs:**
> - **GPIO 6–11**: Internal SPI Flash — **NEVER USE**
> - **GPIO 12**: Strapping pin — avoid for relay (boot failure risk)
> - **GPIO 16–17**: May conflict — use GPIO 19/34 for IR

| GPIO | Function | Component |
|------|----------|-----------|
| 4 | DHT11 Data | DHT11 Module |
| 5 | WS2812B DIN | RGB LED Strip (via 300Ω) |
| 13 | Relay OUT | Relay 1 — Fan |
| 25 | Relay OUT | Relay 2 — Living Room |
| 26 | Relay OUT | Relay 3 — Bedroom |
| 27 | Relay OUT | Relay 4 — Kitchen |
| 14 | Button IN | Button 1 — Fan |
| 15 | Button IN | Button 2 — Living Room |
| 32 | Button IN | Button 3 — Bedroom |
| 33 | Button IN | Button 4 — Kitchen |
| 19 | IR Transmit | IR Transmitter DAT |
| 34 | IR Receive | CHQ1838 OUT (input-only) |
| 2  | WiFi LED | Status LED (onboard LED also blinks) |

**Free GPIOs for expansion:** 18, 21 (I2C SDA), 22 (I2C SCL), 23, 34/35/36/39 (input-only)

---

## 🔌 Wiring Guide

### Relay Modules (×2)

```
ESP32           Relay Module 1          Relay Module 2
──────────────────────────────────────────────────────
GPIO 13  →  IN1 (Fan)
GPIO 25  →  IN2 (Living Room)
                                GPIO 26  →  IN1 (Bedroom)
                                GPIO 27  →  IN2 (Kitchen)
5V ext   →  VCC (both modules) ← external 5V, NOT from ESP32
GND      →  GND (common)

AC load: COM → Phase L · NO → device (lamp/fan)
```
> Jumper JD-VCC: **keep installed**. Active LOW: GPIO=LOW → relay ON.

### DHT11 Module
```
3.3V → VCC · GPIO 4 → DATA · GND → GND
```
Pull-up already on PCB — nothing extra needed.

### IR Transmitter Module
```
3.3V → VCC · GPIO 19 → DAT · GND → GND
```
Resistor already on PCB — nothing extra needed.

### CHQ1838 IR Receiver

```
PINOUT — flat side with text facing you:
Pin1=VCC · Pin2=GND · Pin3=OUT   ← common mistake: Pin1 is VCC, not OUT

3.3V → Pin1 · GND → Pin2 · GPIO 34 → Pin3
+ 47µF capacitor between Pin1(VCC) and Pin2(GND), close to component
```
> Use **47µF** (datasheet spec) — NOT 100nF. Place 10cm+ from IR Transmitter.

### WS2812B LED Strip
```
GPIO 5 → 300Ω → DIN · 5V PSU → 5V · GND → GND (common with ESP32)
```

### Push Buttons
```
GPIO 14/15/32/33 → Button → GND  (PULLUP configured in software)
```

### WiFi LED
```
GPIO 2 → 220Ω → Anode(+) → Cathode(−) → GND
```

### Backup Power (optional)
```
AC 5V adapter → TP4056 IN → 18650 battery → Boost (solder 5V pad) → 5V bus
AC 5V adapter → 1N5819 Schottky → 5V bus  (auto-switchover)
5V bus → ESP32 VIN + Relay VCC
```
> Boost module **defaults to 12V** — must resolder to 5V pad before connecting.

---

## 💻 KMESmart Setup

### Download
→ [kmesmart.com/kmeconfig.html](https://kmesmart.com/kmeconfig.html) — KMEConfig for Windows

### Flash Steps
1. Connect ESP32 via USB → open KMEConfig
2. Select COM port → Connect
3. Tick **Erase** → click **Upload Firmware** → wait
4. Add widgets (table below) → click **Upload Widget**
5. Click **Refresh** → note Device ID

### Widget Configuration

| Widget | Type | Pin OUT | Input | Active | S\|P |
|--------|------|---------|-------|--------|------|
| DHT11 | DHT | 4 | — | DHT11 | — |
| IR HUB | IR Hub | TX:19 | RX:34 | — | — |
| Fan | Relay | 13 | 14 | Active_LOW | Switch |
| Living Room | Relay | 25 | 15 | Active_LOW | Switch |
| Bedroom | Relay | 26 | 32 | Active_LOW | Switch |
| Kitchen | Relay | 27 | 33 | Active_LOW | Switch |
| RGB | RGB | 5 | none | Active_LOW | Push |
| WiFi LED | Wifi Led | 2 | — | Active_LOW | — |

### KME Smart App — GENERAL
```
SWITCHES MODE     : NORMAL
SWITCHES HANDLING : INTERRUPTS
SWITCHES WIRING   : PULLUP
RELAYS MODE       : ACTIVE-LOW   ← most important
CONFIG BUTTON     : GPIO 0 · PULLUP
```

### App — DEVICES
```
0 DHT   GPIO 4  · 1 RGB GPIO 5
2 ONOFF GPIO 13 Switch 14 (Fan)
3 ONOFF GPIO 25 Switch 15 (Living Room)
4 ONOFF GPIO 26 Switch 32 (Bedroom)
5 ONOFF GPIO 27 Switch 33 (Kitchen)
6 IR    TX:19 / RX:34
```

### WiFi Pairing
- Hold GPIO 0 **3 sec** → Smart Connect mode (LED blinks 1s)
- Hold GPIO 0 **5 sec** → AP Mode (LED blinks 3s)
- Open KME Smart App → Add Device

---

## 🟢 CADIO Setup

### About CADIO
CADIO is a complete home automation platform by EgyCAD. It integrates with Google Home, Alexa, and Home Assistant. License: free trial 500 hours, then $7.99 USD one-time permanent per device.

### Download
→ [egycad.com/cadio/downloads/](https://egycad.com/cadio/downloads/)  
Download 4 firmware binary files + ESP Flash Download Tool (PC) OR install CADIO Flasher from Google Play (Android).

### Flash via PC
```
Use ESP Flash Download Tool:
- File 1: 0x1000  → bootloader.bin
- File 2: 0x8000  → partitions.bin
- File 3: 0xe000  → ota_data_initial.bin
- File 4: 0x10000 → firmware.bin

SPI Speed: 80MHz · SPI Mode: DIO
Steps: Connect → ERASE → select 4 files → START
```

### Flash via Android (CADIO Flasher)
Connect ESP32 via USB OTG → open CADIO Flasher → tap START FLASHING. The app auto-detects the chip and downloads the latest firmware automatically.

### First-time Config
After flashing, reset ESP32 and wait 10 seconds. Connect phone to WiFi network with SSID starting "CADIO". Open CADIO app → side menu → Configuration → add ONOFF devices → define GPIO → save → enter home WiFi credentials.

---

## 🔧 Troubleshooting

Full guide: [docs/troubleshooting.md](docs/troubleshooting.md)

| Issue | Cause | Fix |
|-------|-------|-----|
| WiFi unstable | GPIO 7/8 used (SPI Flash) | Use GPIO 13/25/26/27 for relays |
| Boot failure with relay | GPIO 12 strapping pin | Use GPIO 25 instead |
| IR Hub silent | GPIO 16/17 conflict | Use GPIO 19 (TX) and GPIO 34 (RX) |
| CHQ1838 no signal | Wrong pinout + missing cap | Pin1=VCC·Pin2=GND·Pin3=OUT + 47µF |
| Relay ON at boot | Wrong active mode | Set Active_LOW |
| RGB triggers randomly | GPIO conflict | Set RGB Input = none |
| WiFi LED conflicts | GPIO sharing | Move WiFi LED to GPIO 2 |
| Boost outputs 12V | Default pad | Resolder 5V pad first |
| CADIO license expired | 500hr trial ended | Re-flash OR buy $7.99 license |

---

## 🚀 Future Expansion

- [ ] PZEM-004T power meter per room
- [ ] CO₂ / PM2.5 air quality sensor
- [ ] RF433 module (curtains, garage door)
- [ ] OLED display via I2C (GPIO 21/22)
- [ ] Contact sensor door/window alarm
- [ ] Home Assistant via CADIO API

---

## 📄 License

MIT License — see [LICENSE](LICENSE)

---

## 🙏 Credits

- **KMESmart:** [kmesmart.com](https://kmesmart.com) · [github.com/KMESmart](https://github.com/KMESmart)
- **CADIO:** [egycad.com/cadio](https://egycad.com/cadio/)
- **Student:** 阮文強 (Nguyen Van Cuong) · 學號：121170906
