# 🔧 Troubleshooting Guide

Real issues encountered during development and how they were resolved.

---

## Issue 1 — WiFi Unstable / Keeps Disconnecting

**Symptom:** ESP32 connects to WiFi but drops frequently, or cannot connect at all after flashing.

**Root Cause:**  
KMESerial sample code uses GPIO 7 and GPIO 8 as default relay output pins. On ESP32-WROOM-32, these GPIOs are internally connected to the SPI Flash chip. Writing to them disrupts flash read operations, causing firmware corruption and WiFi stack crashes.

**Fix:**  
Replace relay GPIO assignments:

| Before (Wrong) | After (Correct) |
|----------------|-----------------|
| GPIO 7 | GPIO 26 |
| GPIO 8 | GPIO 25 |

Also avoid: GPIO 6, 9, 10, 11 — all connected to SPI Flash.

---

## Issue 2 — Boot Failure / Random Reset After Relay Connected

**Symptom:** ESP32 boots fine without relay, but fails or resets randomly when relay module is connected.

**Root Cause:**  
GPIO 12 is a **strapping pin** on ESP32. Its voltage level at boot determines the flash operating voltage:
- GPIO 12 = LOW at boot → 3.3V flash voltage → normal boot ✅
- GPIO 12 = HIGH at boot → 1.8V flash voltage → boot fails ❌

Relay module optocoupler may pull GPIO 12 HIGH during startup, triggering the wrong flash voltage.

**Fix:**  
Do not use GPIO 12 for relay output. Use **GPIO 25** instead — it has no boot-time restrictions.

---

## Issue 3 — IR Hub Not Working

**Symptom:** IR Transmitter does not send signals. IR Receiver does not receive remote commands.

**Root Cause:**  
GPIO 16 and GPIO 17 can have conflicts on some ESP32 modules (related to PSRAM or internal peripherals). IR Hub functionality was unreliable on these pins.

**Fix:**

| Function | Wrong GPIO | Correct GPIO |
|----------|-----------|-------------|
| IR Transmitter (TX) | 17 | **19** |
| IR Receiver (RX) | 16 | **34** |

GPIO 34 is input-only — no output noise can interfere with signal reception.

---

## Issue 4 — CHQ1838 IR Receiver Not Receiving

**Symptom:** Remote control button press produces no response in KME app, even after correct wiring.

**Root Cause 1 — Wrong pinout:**  
Many online guides show wrong CHQ1838 pinout. The correct pinout (facing the flat side with text):

```
┌─────────┐
│ CHQ1838 │
└─────────┘
  |   |   |
Pin1 Pin2 Pin3
 VCC  GND  OUT    ← Pin1 = VCC (NOT OUT)
```

**Root Cause 2 — Wrong capacitor value:**  
CHQ1838 datasheet requires a **47µF** bypass capacitor on VCC–GND. Using 100nF (0.1µF) provides 470× less capacitance — insufficient filtering causes unstable reception.

**Fix:**
1. Verify pinout matches diagram above
2. Add **47µF electrolytic capacitor** between VCC and GND, placed as close to the component as possible
3. Use **3.3V** supply (safe for GPIO, sufficient for indoor range)
4. Place receiver at least **10cm away** from IR Transmitter to avoid interference

---

## Issue 5 — Relay Always ON at Boot

**Symptom:** Relay clicks ON immediately when ESP32 powers up, before any app command.

**Root Cause:**  
Relay mode configured as `Active_HIGH` instead of `Active_LOW`.  
Tongling JQC-3FF-S-Z relays are **Active LOW** — they activate when GPIO = LOW (default state after boot before firmware initializes).

**Fix:**  
In KMEConfig, set **HIGH OR LOW = Active_LOW** for all relay widgets.

---

## Issue 6 — RGB LED Changes When Relay Button Pressed

**Symptom:** Pressing a relay button also changes RGB LED state unexpectedly.

**Root Cause:**  
RGB widget Input was set to GPIO 13, which is the same GPIO used as output for Relay 1 (Fan).

**Fix:**  
Set RGB widget **Input = none** — RGB does not need a physical button.

---

## Issue 7 — WiFi LED GPIO Conflict

**Symptom:** WiFi LED indicator interferes with Button 2 (Living Room) operation.

**Root Cause:**  
WiFi LED was assigned GPIO 15, which is already used as the input for Button 2.

**Fix:**  
Assign WiFi LED to **GPIO 2** (onboard LED). Note: the onboard blue LED on the ESP32 board will also blink — this is normal behavior.

---

## Issue 8 — Boost Module Outputs 12V Instead of 5V

**Symptom:** Boost module connected to 18650 battery outputs 12V, which would damage ESP32 if connected to VIN.

**Root Cause:**  
The mini DC-DC Boost module defaults to **12V output**. The output voltage is selected by soldering a bridge pad on the back of the module.

**Fix:**  
Before using the Boost module:
1. Remove the default 12V solder bridge
2. Solder the **5V pad** instead
3. Verify output voltage with a multimeter before connecting to ESP32

---

## General Debugging Tips

### Check Serial Log
```
python -m esptool --port COMx --baud 115200 flash_id
```

### Read boot log at 74880 baud (KMESmart default)
```python
import serial, time
s = serial.Serial('COM5', 74880, timeout=1)
s.setDTR(False); s.setRTS(True)
time.sleep(0.1); s.setRTS(False); time.sleep(2)
while True:
    line = s.readline()
    if line: print(line.decode('utf-8', errors='ignore').strip())
```

### Verify CHQ1838 is receiving (camera trick)
Point your phone camera at CHQ1838 and press a remote button.  
- **Purple/white flash visible** → chip is receiving signal, issue is in software config  
- **No flash visible** → wrong pinout or component damaged
