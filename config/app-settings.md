# 📱 KME Smart App — Configuration Guide

## GENERAL Settings

| Setting | Value | Notes |
|---------|-------|-------|
| SWITCHES MODE | NORMAL | |
| SWITCHES HANDLING | INTERRUPTS | More responsive than polling |
| SWITCHES WIRING | PULLUP | Buttons wired to GND |
| RELAYS MODE | **ACTIVE-LOW** | ⚠️ Critical — Tongling relays are active LOW |
| 433MHZ | NO | No RF433 module used |
| SOFTWARE SERIAL | NO | |
| CONFIG BUTTON | GPIO 0 · PULLUP | Built-in boot button |

---

## INDICATORS Settings

| Indicator | GPIO | Mode | Notes |
|-----------|------|------|-------|
| WIFI LED | **2** | ACTIVE-LOW | Onboard LED also blinks — normal |
| CONFIG/CLOUD LED | — | ACTIVE-LOW | Leave empty |
| IR TRANSMIT LED | — | ACTIVE-LOW | Leave empty |
| IR RECEIVE LED | — | ACTIVE-LOW | Leave empty |

---

## DEVICES Table

| Index | Type | GPIO | Switch GPIO | Notes |
|-------|------|------|-------------|-------|
| 0 | DHT | 4 | — | DHT11 temperature & humidity |
| 1 | RGB | 5 | — | WS2812B LED strip |
| 2 | ONOFF | 13 | 14 | Fan relay + button |
| 3 | ONOFF | 25 | 15 | Living room light relay + button |
| 4 | ONOFF | 26 | 32 | Bedroom light relay + button |
| 5 | ONOFF | 27 | 33 | Kitchen light relay + button |
| 6 | IR | TX:19 / RX:34 | — | IR Hub for AC, TV control |

---

## WiFi Pairing Procedure

### Smart Connect Mode (recommended)
1. Press and hold GPIO 0 boot button for **3 seconds**
2. WiFi LED blinks every **1 second** = Smart Connect active
3. Open KME Smart App → Add Device → Smart Connect
4. Enter your home WiFi SSID and password
5. Wait for device to appear in app

### AP Mode (if Smart Connect fails)
1. Press and hold GPIO 0 boot button for **5 seconds**
2. WiFi LED blinks every **3 seconds** = AP Mode active
3. Connect phone WiFi to ESP32 access point (named "CADIO" or similar)
4. Open KME Smart App → Add Device → AP Mode
5. Enter home WiFi credentials
