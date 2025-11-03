# Motorola & Android Diagnostic Codes — Field Manual (Safe / Read-Only Focus)

A compact reference of commonly available Android and Motorola diagnostic codes, test menus, and developer tips. These codes are intended for **information and diagnostics** (IMEI, signal stats, sensor tests, logs). Carriers and OEMs often restrict or disable some codes on retail firmware — results may vary by model and region.

> ⚠️ **Warning / Publication Note:**  
> - This guide intentionally **excludes** OEM provisioning codes or any commands that write IMEI/IMSI/PLMN values, unlock devices, or perform destructive actions.  
> - Some codes may be **disabled** on carrier-locked phones or updated Android builds. Include this disclaimer in any published piece.

---

## How to use these codes

1. Open the **Phone Dialer** and type the code exactly (no extra characters).  
2. Codes that begin with `*#*#` and end with `#*#*` will typically open immediately.  
3. If a code doesn't work, the firmware or carrier likely blocks it. Don’t try to brute-force or modify system files.  
4. For crash logs and deeper diagnostics, enable **Developer Options** → **USB debugging** → use ADB (see commands below).

---

## Quick Dev Setup

- **Enable Developer Options:** Settings → About phone → tap **Build number** 7 times.
- **Useful ADB commands (read-only):**
  - `adb devices` — list connected devices  
  - `adb logcat -d > logcat.txt` — capture logs for diagnostics  
  - `adb shell dumpsys telephony.registry` — telephony state dump  
  - `adb shell dumpsys wifi` — Wi-Fi subsystem info  
  - `adb shell getprop` — list all device properties  

---

## Universal / Common Android Codes (Safe)

| Code | What it Shows |
|------|----------------|
| *#06# | IMEI / MEID / EID display |
| *#*#4636#*#* | Android Testing Menu — Phone, Battery, Usage, Wi-Fi |
| *#*#225#*#* | Calendar info |
| *#*#426#*#* | Google Play Services / FCM diagnostics |
| *#*#232338#*#* | Wi-Fi MAC address |
| *#*#232339#*#* | Wi-Fi signal / throughput test |
| *#*#232331#*#* | Bluetooth test |
| *#*#7262626#*#* | Field test / signal monitor |
| *#*#1472365#*#* | GPS test and config |
| *#*#2663#*#* | Touchscreen firmware version |
| *#*#3264#*#* | RAM / memory info |
| *#*#0*#*#* | LCD / screen test |
| *#*#0842#*#* | Vibration + backlight test |
| *#*#0289#*#* | Audio test |
| *#*#0588#*#* | Proximity sensor test |
| *#*#0673#*#* / *#*#0288#*#* | Audio loopback tests |
| *#*#0589#*#* | Light sensor test |
| *#*#1234#*#* | Firmware version |
| *#*#232337#*#* | Bluetooth device address |
| *#*#1472#*#* | GPS quick test |

---

## Sensor & Hardware Tests

- **Display / LCD:** `*#*#0*#*#*` — RGB patterns, touch test  
- **Touch:** `*#*#2663#*#*` — firmware version & calibration  
- **Camera:** via CQATest or Camera2 API logs  
- **Microphone / Speaker:** `*#*#0289#*#*` / `*#*#0673#*#*`  
- **GPS:** `*#*#1472365#*#*` or `adb shell dumpsys location`  
- **Battery:** `*#*#4636#*#*` → Battery info (health, voltage, cycles)

---

## Troubleshooting Quick Recipes

- **SIM status screenshot:** Settings → Network & internet → Mobile network → SIM status  
- **Signal metrics:** Use `*#*#4636#*#*` → RSRP, RSRQ, SINR / RSSI  
- **APN page:** Settings → Network & internet → Mobile network → Advanced → APN  
- **Log capture:**  
  ```bash
  adb logcat -d > logcat.txt
  adb bugreport > bugreport.zip
