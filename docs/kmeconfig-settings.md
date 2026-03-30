# ⚙️ KMEConfig PC Tool — Complete Settings

## Step-by-step Flash Process

1. Connect ESP32 to PC via USB-C cable
2. Open KMEConfig tool
3. Select correct **COM port** from dropdown
4. Click **Connect to COM Port**
5. Check **Erase** checkbox (recommended for fresh install)
6. Click **Upload Firmware** → wait for "Done"
7. Add and configure all widgets below
8. Click **Upload Widget**
9. Click **Refresh** → note Device ID shown

---

## Widget Configuration Table

| Widget Label | Type | Pin Output | Input Pin | Active Mode | Pull Type | S\|P |
|---|---|---|---|---|---|---|
| DHT11 | DHT | 4 | — | DHT11 | — | — |
| ĐIỀU KHIỂN IR HUB | IR Hub | TX: 17→**19** | RX: 16→**34** | — | — | — |
| QUẠT | Relay (Switch) | 13 | 14 | Active_LOW | Active_LOW | Switch |
| ĐÈN PHÒNG KHÁCH | Relay (Switch) | 25 | 15 | Active_LOW | Active_LOW | Switch |
| ĐÈN PHÒNG NGỦ | Relay (Switch) | 26 | 32 | Active_LOW | Active_LOW | Switch |
| ĐÈN PHÒNG BẾP | Relay (Switch) | 27 | 33 | Active_LOW | Active_LOW | Switch |
| RGB | RGB | 5 | none | Active_LOW | Active_LOW | Push |
| WiFi Led | Wifi Led | 2 | — | Active_LOW | — | — |

---

## Important Notes

- **Do NOT add a Remote widget** if IR Hub is already configured — they conflict
- **RGB Input must be "none"** — if set to any GPIO shared with relay, it will trigger unexpectedly
- **WiFi LED on GPIO 2** — the onboard blue LED will also blink; this is normal
- After any change: always **Save → Upload Widget** before testing
