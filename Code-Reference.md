# 📱 Motorola / Android Diagnostic Codes Reference Guide

Clear, professional, and safe for publication.  
This guide collects **publicly known, non-destructive Android and Motorola diagnostic codes**, grouped by purpose with short descriptions and usage notes.

Codes that could be destructive (factory reset, wipe) are clearly marked with ⚠️ **DANGEROUS** and explained so readers don’t accidentally brick a device.  
Include screenshots of safe menus (Testing Menu, CQATest, SIM status) to add credibility.

---

## 🧭 Quick Usage Notes (Safe Practice)

1. ☎️ Enter codes in the **phone dialer exactly as shown** — no spaces.  
2. 🔍 Many codes are **read-only**; they show information or run tests only.  
3. 🔒 Carriers/OEMs often disable some codes on locked firmware.  
4. 🚫 Don’t change values in service menus unless you know what you’re doing.  
5. 🧑‍💻 Enable **Developer Options** → tap *Build number* seven times.  
6. 🪪 Safe ADB commands for logs:

```bash
adb logcat -d > logcat.txt
adb shell dumpsys telephony.registry
```

---

## 🧾 Table of Contents

1. 🔹 Universal / Safe Android Codes  
2. 🔹 Display, Touch, Audio, and Sensor Tests  
3. 🔹 Connectivity and Network Info Codes  
4. 🔹 Motorola / Vendor Engineering Menus  
5. 🔹 Service & Carrier Info (Read-Only)  
6. 🔹 Developer & ADB Commands  
7. 🔹 Support Script Template  
8. 🔹 Warnings and Escalation Guide  

---

## 1️⃣ Universal / Safe Android Codes

| 📟 Code | 🧩 Description |
|:-------:|:---------------|
| `*#06#` | Show IMEI / MEID / EID |
| `*#*#4636#*#*` | Android Testing Menu: Phone, Battery, Usage, Wi-Fi |
| `*#*#225#*#*` | Calendar sync info |
| `*#*#426#*#*` | Google Play Services / FCM diagnostics |
| `*#*#232338#*#*` | Wi-Fi MAC address |
| `*#*#232331#*#*` | Bluetooth test |
| `*#*#1472365#*#*` | GPS test and satellite info |
| `*#*#2663#*#*` | Touchscreen firmware version and test |
| `*#*#0842#*#*` | Vibration & backlight test |
| `*#*#0*#*#*` | LCD / color pattern test |
| `*#*#197328640#*#*` | Engineering mode (Qualcomm variants) |
| `##7764726` | Motorola programming menu (carrier/OEM restricted) |
| `*#*#7262626#*#*` | Field test (varies by OEM) |

---

## 2️⃣ Developer / ADB Diagnostic Commands (Safe)

| 💻 Command | 🧩 Purpose |
|:-----------|:------------|
| `adb devices` | List connected devices |
| `adb bugreport > bugreport.zip` | Full diagnostic bundle |
| `adb logcat -d > logcat.txt` | Capture logs |
| `adb shell dumpsys telephony.registry > telephony.txt` | Radio + SIM status |
| `adb shell dumpsys ims > ims.txt` | IMS registration info |
| `adb shell dumpsys connectivity > connectivity.txt` | Network state dump |
| `adb shell getprop ro.product.model` | Device model |
| `adb shell getprop gsm.operator.numeric` | Carrier MCC+MNC |
| `adb shell content query --uri content://telephony/carriers/current` | APN info (may be restricted) |

---

## 3️⃣ ⚙️ Fastboot Commands (Authorized Use)

| ⚡ Command | 🧩 Description |
|:-----------|:---------------|
| `fastboot devices` | List connected fastboot-mode devices |
| `fastboot getvar all` | Show device boot variables |
| `fastboot oem get_unlock_data` | Retrieve unlock string (for OEM portal) |
| `fastboot oem device-info` | Show bootloader lock status |
| `fastboot flash boot boot.img` | Flash signed boot image (⚠️ advanced use) |
| `fastboot flashing unlock` / `fastboot flashing lock` | Unlock/lock bootloader (⚠️ wipes data) |

---

## 4️⃣ 📲 Handy Apps (No Root Required)

- 📶 **Network Cell Info Lite**, **LTE Discovery**, **Signal Spy** — live signal metrics  
- 🧰 **Device Info HW** — hardware inventory  
- 🖥️ **Termux** — local shell scripting  

---

## 5️⃣ 🧩 What to Include When Escalating to Carrier/OEM Support

When opening a provisioning or network ticket, include:

- 📱 **IMEI:** output from `*#06#`  
- 💳 **ICCID / IMSI:** from SIM status or `*#*#4636#*#*`  
- 🚫 **Error message:** e.g., “Emergency calls only”, “Not registered on network”  
- 📡 **Signal metrics:** RSRP / RSRQ / SINR (Testing Menu or CQATest)  
- 🕓 **Timestamp + location:** approximate time and area of issue  

---

## 6️⃣ 🧩 Publishing Tips

- 🟢 Group codes into **Safe / Diagnostic / Dangerous** categories.  
- 🧩 Add annotated screenshots of `*#*#4636#*#*` and CQATest.  
- 🪪 Include an **ADB quick-start** for capturing logs.  
- ⚠️ Emphasize that modifying carrier settings or provisioning data is **not permitted**.  
- 📘 Offer a **two-page cheat sheet PDF**:  
  - Page 1 → Codes + ADB summary  
  - Page 2 → Troubleshooting + support template  

---

## 7️⃣ 🧰 Optional Deliverables

You can extend this with:

- 📄 **Two-Page PDF Cheat Sheet** — print/distribute format  
- 🧮 **Expanded 50-Code Reference** — detailed list + screenshots  
- 🐍 **Diagnostic Collector Script (Python)** — automated log collector with PII redaction  
- 📱 **TelemetryCollector.kt (Kotlin)** — Android SDK snippet for diagnostics  

---

## 8️⃣ 🚀 Next Step

**Which do you want next?**  
- 🧾 PDF cheat sheet  
- 📚 Expanded 50-code Markdown  
- 🧠 Python diagnostic collector  
- 📲 Android Kotlin telemetry module
