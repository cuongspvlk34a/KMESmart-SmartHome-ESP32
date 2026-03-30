# 🟢 CADIO Home Automation — Setup Guide

**Platform:** [egycad.com/cadio](https://egycad.com/cadio/)  
**Downloads:** [egycad.com/cadio/downloads/](https://egycad.com/cadio/downloads/)  
**Docs:** [egycad.com/cadio/docs/discover-cadio/](https://egycad.com/cadio/docs/discover-cadio/)

---

## About CADIO

CADIO is a complete home automation platform by EgyCAD. Like KMESmart, it uses pre-compiled binary firmware — no programming required. Key differentiators:

- Integrates with **Home Assistant** via CADIO API
- **CADIO Flasher** app allows flashing directly from Android phone via OTG — no PC needed
- Firmware auto-updates via the Flasher app
- Hybrid local + cloud control

**License model:** Free trial = 500 operating hours (renewable by re-flashing). Permanent license = $7.99 USD one-time per device (in-app purchase via Google/Apple).

---

## Supported Chips

- ESP8266
- ESP32
- ESP32-S2
- ESP32-S3
- ESP32-C3

---

## Method 1 — Flash via Android Phone (Easiest)

### Requirements
- Android phone with OTG support
- USB OTG cable
- USB-to-Serial adapter (CH340, CP2102, FTDI) or ESP32 DevKit with onboard USB

### Steps
1. Install **CADIO Flasher** from Google Play Store
2. Connect ESP32 to Android phone via OTG
3. Open CADIO Flasher
4. App auto-detects ESP module and downloads latest firmware
5. Tap **START FLASHING**
6. Wait for completion → Reset ESP32

---

## Method 2 — Flash via PC (ESP Flash Download Tool)

### Download Required Files
From [Downloads Center](https://egycad.com/cadio/downloads/):
- ESP32 Firmware (4 binary files in folders named by address)
- ESP Flash Download Tool

### Firmware File Addresses

| File | Address |
|------|---------|
| bootloader.bin | 0x1000 |
| partitions.bin | 0x8000 |
| ota_data_initial.bin | 0xe000 |
| firmware.bin | 0x10000 |

### Flash Steps
1. Open ESP Flash Download Tool → select **ESP32** → **Develop** mode
2. Connect ESP32 to PC via USB
3. Select correct **COM port**
4. Click **ERASE** (important — erase existing firmware first)
5. Add all 4 binary files with their addresses (values turn green when ticked)
6. Set SPI Speed: **80MHz**, SPI Mode: **DIO**
7. Tick all 4 files → Click **START**
8. After completion → Reset ESP32 → wait 10 seconds

> Some ESP modules require GPIO 0 (BOOT button) held down during flashing to accept the firmware.

---

## First-time Configuration

After successful flash and reset:

1. On your phone, scan for WiFi networks
2. Connect to the network with SSID starting with **"CADIO"** (created by ESP32)
3. Open **CADIO Home Automation** app
4. From side menu → **Configuration**
5. App automatically connects and opens the **Info file** page
6. Scroll down to **Devices table** → add ONOFF devices
7. Set **output GPIO** and **switch GPIO** for each device
8. Click **Save**
9. Configuration page opens → enter your home WiFi SSID and password
10. Enter a unit name → Save → device connects to home WiFi

---

## Device Configuration (Info File)

Use the same GPIO assignments as the KMESmart project:

| Device | Type | Output GPIO | Switch GPIO |
|--------|------|-------------|-------------|
| Fan | ONOFF | 13 | 14 |
| Living Room Light | ONOFF | 25 | 15 |
| Bedroom Light | ONOFF | 26 | 32 |
| Kitchen Light | ONOFF | 27 | 33 |
| DHT11 Sensor | DHT | 4 | — |
| RGB LED | RGB | 5 | — |

---

## License Management

- Trial license is activated automatically after flashing
- To renew trial: erase flash → re-flash firmware
- To buy permanent license: open CADIO app → unit actions menu → **License Manager** → purchase ($7.99 USD)
- Permanent license is linked to the device MAC address

---

## Integration with Home Assistant

CADIO supports Home Assistant integration via CADIO API. Refer to the official CADIO documentation for setup instructions: [egycad.com/cadio/docs](https://egycad.com/cadio/docs/)

---

## Wiring

CADIO uses the same hardware wiring as KMESmart. Refer to the main [README.md](../README.md) wiring guide — all GPIO assignments and component connections are identical.
