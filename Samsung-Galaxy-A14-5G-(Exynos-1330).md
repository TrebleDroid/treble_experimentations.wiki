# 📱 Samsung Galaxy A14 5G (a14x)

> **Status:** Windows install guide *(Linux coming soon)*

---

## 🧾 Device Information

| Feature                | Value                 |
| ---------------------- | --------------------- |
| **Stock Android**      | Android 13 (One UI 5) |
| **Tested Android**     | Android 15 (One UI 7) |
| **SoC**                | Exynos 1330           |
| **System-as-Root**     | Enabled               |
| **VNDK Lite**          | Disabled              |
| **Architecture**       | ARM64                 |
| **VNDK Version**       | 33                    |
| **Dynamic Partitions** | Enabled               |

---

Tested By: isaaccoder13 - SM-A146(M), A146MUBSCDZB2 @ 4/14/2026

## 📦 GSI Requirements

* Requires **ARM64 A/B (arm64-ab)** GSIs

**Example:**

```
system-arm64-ab.img.xz
```

---

## ⚙️ Prerequisites

* 🔓 Bootloader unlocked
* 🛠️ Custom recovery installed (**TWRP recommended**, as it has a custom fastboot.)
* 🚫 vbmeta disabled for the custom recovery and GSI (in most cases, in LineageOS you can use with vbmeta stock.)
* 📶 Not carrier locked *(recommended)*

### 🧰 Tools

* [7-Zip](https://www.7-zip.org/)
* [TWRP](https://twrp.me/samsung/Samsung_Galaxy_A14_5G.html)
* [ADB / Fastboot (Platform Tools)](https://developer.android.com/tools/releases/platform-tools)
* [Odin](https://samsungodin.com/)
* [LZ4](https://github.com/lz4/lz4)
* [vbmeta-disable-verification](https://github.com/libxzr/vbmeta-disable-verification)

### 📁 Files Needed

* Stock firmware (**AP file recommended**)
* Your GSI image

  * 👉 [GSI List](https://github.com/TrebleDroid/treble_experimentations/wiki/Generic-System-Image-%28GSI%29-list)

---

## 🔓 Unlock Bootloader

1. Go to:
   **Settings → About phone → Software information**
2. Tap **Build number** 7 times
3. Enable **OEM unlocking** in Developer Options
4. Power off the device
5. Hold **Volume Up + Volume Down**, then plug USB
6. Hold **Volume Up** to unlock

> ⚠️ **WARNING**
>
> * This will **factory reset** your device
> * **Knox will be permanently tripped**

---

## 🛠️ Install TWRP + Patch vbmeta

### 1️⃣ Prepare Files

* Download stock firmware (or AP file) + `TWRP.tar`
* Extract AP file and obtain:

  * `vbmeta.img.lz4`
  * `vbmeta_system.img.lz4`

### 2️⃣ Decompress

```bash
lz4 -d vbmeta.img.lz4 vbmeta.img
lz4 -d vbmeta_system.img.lz4 vbmeta_system.img
```

### 3️⃣ Patch vbmeta

```bash
./vbmeta-disable-verification vbmeta.img vbmeta_patched.img
./vbmeta-disable-verification vbmeta_system.img vbmeta_system_patched.img
```

### 4️⃣ Rename

* `vbmeta_patched.img → vbmeta.img`
* `vbmeta_system_patched.img → vbmeta_system.img`

### 5️⃣ Create Archive

* Use **7-Zip**
* Include **ONLY patched vbmeta files** in the `.tar`

### 6️⃣ Flash with Odin

* **AP:** TWRP `.tar`
* **USERDATA:** patched vbmeta `.tar`
* Disable **Auto-Reboot**

### 7️⃣ Boot to Recovery

* Hold **Power + Volume Down**
* Quickly switch to **Power + Volume Up**

### 8️⃣ Format Data (TWRP)

```
Wipe → Format Data → type "yes"
```

---

## 📲 Install GSI

1. Boot into **Fastboot mode**

2. Flash system:

```bash
fastboot flash system system.img
```

3. Reboot into recovery

4. ⚠️ **Format Data in TWRP (REQUIRED)**

5. Reboot into system

---

## 🚀 First Boot

* ⏱️ Takes **2–5 minutes**
* 🔁 If bootloop occurs:

  * Reflash
  * Wipe again
  * Still broken? → Open an issue

---

## 📝 Notes

* Some GSIs *(especially Android 15+)* may not boot
* Use **PHH settings** for fixes

---

# 📊 GSI Test Report

## 🧾 Basic Info

* **Name:** *LineageOS 21.0*
* **Build Date:** *21/06/2025 (M-D-Y)*
* **Android Version:** *14*
* **GApps:** ✅
* **Type:** *ARM64 A/B (arm64-ab), VNDK 33, bgN, Non-root*

---

## ⚙️ Flash Info

* **Method:** Fastboot (flash) + TWRP (wipe)

**Wipes Performed:**

* System: Auto (GSI flash)

* Data: ✅

* Cache: ✅

* **vbmeta:** Patched

---

## 🚀 Boot Status

* **Booted:** ✅
* **Boot Time:** ~2–3 minutes
* **Issues:** None

---

## 📶 Network

### SIM

* [x] Detected
* [x] Carrier shown
* [x] Connected

### Signal

* [x] Bars visible
* [x] Stable
* [x] Correct type (4G/5G)

### Mobile Data

* [x] Toggle works
* [x] Icon appears
* [x] Internet works

### Calls & SMS

* [x] Outgoing calls
* [x] Incoming calls
* [x] SMS send/receive

### APN

* [x] Auto APN *(needed SIM toggle)*
* [ ] Manual APN

### IMS / VoLTE

* [ ] VoLTE available *(ghost entry)*
* [ ] VoLTE working
* [ ] IMS registered

---

## 📷 Camera

* [x] Camera opens
* [x] Rear works
* [x] Front works
* [x] Video works
* [x] Flash works
* [ ] HDR *(missing option)*

---

## 🔊 Audio

* [x] Speaker *(slightly quieter than stock)*
* [x] Earpiece
* [x] Microphone
* [x] Headphones
* [ ] Bluetooth audio *(connection issues)*

---

## 🔐 Biometrics

* [x] Fingerprint detect
* [x] Fingerprint unlock
* [ ] Face unlock *(missing)*

---

## 📡 Connectivity

* [x] Wi-Fi stable
* [ ] Bluetooth *(detects but won’t connect)*
* [x] GPS
* [x] Hotspot *(slower)*

---

## 🧭 Sensors

* [x] Accelerometer
* [x] Gyroscope
* [x] Proximity
* [x] Light sensor

---

## 🔋 Battery

* [x] Charging
* [x] Fast charging
* [x] Normal drain
* [x] Idle drain normal

---

## 🎮 Performance

* **Smoothness:** Slightly smoother than stock
* **App Speed:** Faster
* **Thermals:** Runs cooler than stock
* **Gaming:** *(not tested)*

---

## 🔧 System

* [x] IMEI (*#06#*)
* [ ] Baseband *(missing)*
* [x] SELinux (Enforcing)
* [ ] SafetyNet / Play Integrity *(failed)*

---

## 🐞 Bugs / Issues

* *(Add here)*

---

## 📝 Additional Notes

* *(Add here)*

---

## 🧠 Verdict

* [ ] Daily driver
* [ ] Usable with bugs
* [x] Testing only
* [ ] Not usable

---