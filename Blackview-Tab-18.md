# [GUIDE] Blackview Tab 18 — Installing LineageOS 20 (GSI) — Tested & Working

> **Device:** Blackview Tab 18 (`Tab18_NEU`, TP769) · MediaTek Helio G99 (MT6789)
> **ROM:** AndyYan LineageOS 20 TrebleDroid GSI (Android 13), `arm64_bvN`
> **Status:** Boots and works as daily driver. Tested on stock firmware `Tab18_NEU_TP769_V1.0_01_20240104V05`.

As far as I know there is no custom ROM, recovery or dedicated thread for the Blackview Tab 18. This guide documents a working way to get LineageOS 20 on it using a GSI. I also include the mistakes I made, so you don't have to repeat them.

---

## ⚠️ Disclaimer

You do this at your own risk. Unlocking the bootloader **wipes the device**. A wrong command on a MediaTek device can leave it unbootable or kill your IMEI/WiFi calibration. **Read the whole guide before starting.** I'm not responsible for bricked tablets.

---

## Table of contents

1. [Device facts (why a GSI works)](#1-device-facts-why-a-gsi-works)
2. [What works / what doesn't](#2-what-works--what-doesnt)
3. [Requirements](#3-requirements)
4. [Step 1 — Unlock bootloader & root (optional)](#step-1--unlock-the-bootloader)
5. [Step 2 — Back up your partitions (do not skip)](#step-2--back-up-your-partitions-do-not-skip)
6. [Step 3 — Download the GSI](#step-3--download-the-gsi)
7. [Step 4 — Test it first with DSU](#step-4--test-it-first-with-dsu-no-risk)
8. [Step 5 — Fastboot driver on Windows](#step-5--fastboot-driver-on-windows)
9. [Step 6 — Flash permanently](#step-6--flash-permanently)
10. [⛔ Critical: do NOT disable vbmeta verification](#-critical-do-not-disable-vbmeta-verification)
11. [Troubleshooting](#troubleshooting)
12. [Post-install tips](#post-install-tips)
13. [Restoring stock](#restoring-stock)
14. [Credits](#credits)

---

## 1. Device facts (why a GSI works)

Output of `getprop` on stock firmware:

| Property | Value | Meaning |
|---|---|---|
| `ro.build.version.release` | 13 | System is Android 13 |
| `ro.vendor.build.version.release` / `sdk` | 12 / 31 | **Vendor is Android 12 (VNDK 31)** |
| `ro.board.first_api_level` | 31 | Vendor frozen at API 31 |
| `ro.treble.enabled` | true | Treble compliant → GSIs supported |
| `ro.build.ab_update` | true | A/B device |
| `ro.virtual_ab.enabled` | true | Virtual A/B |
| `ro.boot.dynamic_partitions` | true | `super` partition (~9 GB) |
| `ro.product.cpu.abi` | arm64-v8a | Use **arm64** GSIs |
| `ro.board.platform` | mt6789 | Helio G99 |
| `ro.hardware.gatekeeper` | trustkernel | **TrustKernel TEE** (important, see below) |
| Kernel | 5.10 (android12-5.10 GKI) | |

Logical partitions inside `super` (slot A): `system_a` (~2.16 GB), `product_a` (~2.65 GB), `vendor_a`, `vendor_dlkm_a`, `odm_dlkm_a`. There is **no separate recovery partition**: recovery and fastbootd live in `vendor_boot`.

**Closest reference device:** UMIDIGI G7 Tab Pro. It has the same MT6789, the same TrustKernel TEE and the same vendor API 31. Its [TrebleDroid wiki page](https://github.com/TrebleDroid/treble_experimentations/wiki/UMIDIGI-G7-Tab-Pro) was the key to getting this working.

---

## 2. What works / what doesn't

Tested on LineageOS 20 `arm64_bvN` (20251021):

| Feature | Status |
|---|---|
| Boot | ✅ |
| Display / brightness | ✅ |
| Touchscreen | ✅ |
| WiFi | ✅ |
| Audio (speakers) | ✅ |
| Camera | ✅ |
| Encryption (/data FBE) | ✅ |
| Bluetooth | ❓ not tested yet |
| GPS | ❓ not tested yet |
| SIM / mobile data | ❓ not tested yet |

If you test the ❓ items, please reply in the thread so I can update this table.

**Android 14+ GSIs (LineageOS 21/22/23, crDroid, etc.):** probably will **not** boot unpatched. On the UMIDIGI, the TrustKernel TEE refuses KeyMint when the reported Android version differs from the provisioned one, so `/data` never mounts. The UMIDIGI community uses a "GSI KeyMint Patcher" for this. I have **not** tested it on the Tab 18. Stick with LineageOS 20 (Android 13) unless you want to experiment.

---

## 3. Requirements

- Blackview Tab 18 with a charged battery (> 60 %)
- A Windows PC (Linux/macOS also work, but drivers differ)
- A **data** USB cable
- [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) (adb + fastboot)
- [Google USB Driver](https://developer.android.com/studio/run/win-usb) (`usb_driver_r13-windows.zip`) — needed for fastboot mode on Windows
- ~15 GB free on the PC (backup ≈ 10.5 GB + ROM)

---

## Step 1 — Unlock the bootloader

> ⚠️ This wipes the tablet.

1. **Settings → About tablet** → tap **Build number** 7 times.
2. **Settings → System → Developer options** → enable **OEM unlocking** and **USB debugging**.
3. On the PC:
   ```
   adb reboot bootloader
   fastboot flashing unlock
   ```
   Confirm on the tablet with the volume keys.
4. Verify:
   ```
   fastboot getvar unlocked
   ```
   → `unlocked: yes`

From now on you'll see an **"Orange State: your device has been unlocked and can't be trusted"** screen for 5 seconds on every boot. That's normal.

**Root (optional but recommended for the backup step):** patch the stock `init_boot` with Magisk and flash it. Magisk keeps working after installing the GSI (it lives in `init_boot`, which we don't touch). Just install the Magisk APK again afterwards.

---

## Step 2 — Back up your partitions (do not skip)

On MediaTek devices, these partitions are **unique to your unit** and are **not included in any stock firmware**:

| Partition | Contains |
|---|---|
| `nvram`, `nvdata`, `nvcfg` | IMEI, WiFi/BT MAC & calibration |
| `protect1`, `protect2` | Modem / network data |
| `proinfo` | Device-specific production info |
| `persist` | Sensor calibration, etc. |

Lose them and you lose WiFi/BT/IMEI **forever**. With root, back up **every partition except `userdata`** straight to the PC:

```bash
# Linux / Git Bash on Windows (Git Bash: run `export MSYS_NO_PATHCONV=1` first!)
mkdir -p TabBackup18
for p in $(adb shell ls /dev/block/by-name | tr -d '\r' | grep -vxE 'userdata|sda|sdb|sdc'); do
  adb exec-out "su -c 'dd if=/dev/block/by-name/$p bs=4194304 2>/dev/null'" > "TabBackup18/$p.img"
done
sha256sum TabBackup18/*.img > TabBackup18/SHA256SUMS.txt
```

Notes:
- `sda`, `sdb`, `sdc` are **whole UFS LUNs**. `sdc` contains `userdata` (~228 GB), so skip them.
- `bootloader1` / `bootloader2` are dangling symlinks to `lk1`/`lk2` on this device, so they will produce empty files. Delete them. The real LK is in `lk_a` / `lk_b`.
- `super.img` is ~9 GB. Over USB it takes several minutes.
- `nvcfg` is mounted read-write while Android runs, so its hash can differ on the first pass. Dump it again and compare `sha256sum` against the device:
  ```
  adb shell su -c "sha256sum /dev/block/by-name/nvcfg"
  ```

Also keep the **stock firmware** for your model and **SP Flash Tool** around as a last-resort unbrick tool.

---

## Step 3 — Download the GSI

From AndyYan's SourceForge: **https://sourceforge.net/projects/andyyan-gsi/files/lineage-20-td/**

| File | Size | Use |
|---|---|---|
| `lineage-20.0-20251021-UNOFFICIAL-arm64_bvN.img.gz` | ~1.0 GB | Vanilla, **no GApps**, no root — what I used |
| `lineage-20.0-20251021-UNOFFICIAL-arm64_bgN-signed.img.gz` | ~1.2 GB | With GApps |

Naming: `arm64` = 64-bit · `b` = A/B (system-as-root) · `v` = vanilla / `g` = GApps · `N` = no superuser / `S` = PHH superuser.
**Do not** use the `vndklite` builds.

Extract the `.img` (≈ 2.24 GB) and **keep the `.img.gz` too**, because DSU uses the compressed file:
```
gunzip -k lineage-20.0-20251021-UNOFFICIAL-arm64_bvN.img.gz
```

---

## Step 4 — Test it first with DSU (no risk)

DSU (Dynamic System Updates) boots the GSI **temporarily** without touching your stock system or data. If it doesn't boot, a reboot brings you back to stock.

```bash
adb push lineage-20.0-20251021-UNOFFICIAL-arm64_bvN.img.gz /sdcard/Download/lineage.img.gz
adb shell setprop persist.sys.fflag.override.settings_dynamic_system true
adb shell am start-activity \
  -n com.android.dynsystem/com.android.dynsystem.VerificationActivity \
  -a android.os.image.action.START_INSTALL \
  -d file:///storage/emulated/0/Download/lineage.img.gz \
  --el KEY_SYSTEM_SIZE 2242465792 \
  --el KEY_USERDATA_SIZE 8589934592
```

- `KEY_SYSTEM_SIZE` = **uncompressed** `.img` size in bytes (check yours with `ls -l`).
- `KEY_USERDATA_SIZE` = 8 GB of scratch data for the test.
- The tablet asks for your **PIN/pattern**. Then a notification shows the install progress (~5–10 min).
- When it says **Restart**, tap it and LineageOS boots. Test WiFi, touch, audio, camera, etc.
- Reboot normally to go back to stock.

If DSU boots fine, the permanent install will too, **as long as you follow the vbmeta rule below.**

---

## Step 5 — Fastboot driver on Windows

On Windows, **adb works out of the box, but fastboot mode does not**. The tablet shows up in Device Manager as **"Android"** with a yellow triangle (`USB\VID_0E8D&PID_201C`, a MediaTek ID). Google's driver doesn't list that ID, so you have to force it:

1. Download and extract the **Google USB Driver** (`usb_driver_r13-windows.zip`).
2. Put the tablet in fastboot (`adb reboot bootloader`).
3. Device Manager → right-click **Android** → **Update driver**.
4. **Browse my computer** → **Let me pick from a list** → **Show all devices** → **Next**.
5. **Have Disk…** → browse to `usb_driver\android_winusb.inf` → OK.
6. Choose **Android Bootloader Interface** → **Next** → accept the "cannot verify compatibility" warning.
7. Check: `fastboot devices` should list the tablet.

---

## Step 6 — Flash permanently

> ⚠️ Wipes all user data. Make sure Step 2 is done.

```bash
# 1. Reboot to fastbootd (userspace fastboot)
adb reboot fastboot
fastboot getvar is-userspace          # must say: yes
fastboot getvar snapshot-update-status # must say: none (no pending OTA merge)

# 2. Flash the GSI to the current slot
fastboot flash system_a lineage-20.0-20251021-UNOFFICIAL-arm64_bvN.img

# 3. Wipe data — NOT with `fastboot -w` (see below)
fastboot erase metadata
fastboot erase userdata

# 4. Reboot
fastboot reboot
```

Notes:
- There's enough free space in `super`, so you **don't need** to delete `product_a`. Leave it alone: DSU booted fine with stock `product`.
- **`fastboot -w` does nothing on this device.** Blackview's fastbootd has no Fastboot HAL. It prints `wipe task partition not found: userdata` and silently skips the wipe. Use `fastboot erase metadata` + `fastboot erase userdata` instead.
- **Do not touch vbmeta.** Read the next section.
- First boot takes **3–5 minutes** (it creates and encrypts a new `/data`). Be patient.

---

## ⛔ Critical: do NOT disable vbmeta verification

Most GSI guides tell you to run:

```
fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img
```

**On the Tab 18 this breaks the boot.** The TrustKernel TEE binds the encryption keys to the verified-boot state. If you disable verification, `/data` can't be decrypted, and every boot ends on the recovery screen:

> *Can't load Android system. Your data may be corrupt…* — **Try again / Factory data reset**

Factory reset from that screen **does not help**, and neither does erasing `userdata`/`metadata`/`misc`. The recovery log shows `Command: "/system/bin/recovery"` with **no arguments and no reason**, which is misleading.

**The GSI boots fine with the stock, untouched vbmeta.** That's also why DSU works. The same behavior is documented on the UMIDIGI G7 Tab Pro (same SoC + TEE).

If you already disabled it, restore your original `vbmeta_a` from the backup **without flags**, from the **LK bootloader** (not fastbootd, because fastbootd fails with `No such file or directory`):

```bash
fastboot reboot bootloader
fastboot getvar is-userspace     # must say: no
fastboot flash vbmeta_a vbmeta_a.img
fastboot erase metadata
fastboot erase userdata
fastboot reboot
```

---

## Troubleshooting

### Stuck on "Can't load Android system" and can't reach fastboot with buttons
The usual MediaTek key combos (Power + Vol Down / Vol Up) only got me to the Blackview logo or straight back to recovery. What works **from inside recovery**:

1. On the "Can't load Android system" screen, **hold Power and press Vol Up once**, then release both.
2. The full recovery menu appears (`Reboot system now`, `Enter fastboot`, `View recovery logs`, …).
3. Select **Enter fastboot** (Vol keys to move, Power to confirm), which drops you into fastbootd.
4. From fastbootd: `fastboot reboot bootloader` if you need LK (e.g. to flash vbmeta).

### `adb push /sdcard/...` goes nowhere on Git Bash (Windows)
Git Bash rewrites paths that start with `/` into Windows paths. Run `export MSYS_NO_PATHCONV=1` before any `adb`/`fastboot` command that uses device paths.

### Device shows as `unauthorized` in adb
Unlock the screen and accept the **"Allow USB debugging?"** prompt (tick "Always allow"). If it never appears: Developer options → **Revoke USB debugging authorizations**, then replug.

### "MT65xx Preloader" appears briefly in Device Manager
Normal. It's the first boot stage (`VID_0E8D&PID_2000`). It only matters for SP Flash Tool / mtkclient.

### Reading the reason a boot failed
Recovery menu → **View recovery logs**. Scroll past the filesystem table (~15–25 %) and look for `Command:`, `stage is`, `reason is`, `ro.boot.bootreason`, `ro.boot.mode`.

---

## Post-install tips

- **Privacy:** Settings → Network → **Private DNS** → `dns.adguard-dns.com` (system-wide tracker/ad blocking).
- **Apps without Google:** [F-Droid](https://f-droid.org) → **Aurora Store** (Play Store apps without a Google account) / **Obtainium** (updates from GitHub releases).
- **Root:** install the Magisk APK again. `init_boot` is still patched from stock.
- **Never relock the bootloader** with a GSI installed.
- **Updates:** new LineageOS 20 builds can be flashed over the top in fastbootd (`fastboot flash system_a new.img` + `fastboot reboot`). Switching between vanilla/GApps or to a different ROM family is safer with a wipe.

---

## Restoring stock

Two options:

1. **Recommended:** official firmware with **SP Flash Tool** in **"Download Only"** mode.
   **Never use "Format All + Download"**, because it erases `nvram`/`protect` (your IMEI/WiFi calibration).
2. **From your own backup:** flash back `super.img` (contains the stock `system_a`) and `vbmeta_a.img` from LK fastboot, then wipe `userdata`/`metadata`.
   *I haven't needed this yet, so treat it as untested.*

---

## Credits

- **[AndyYan](https://sourceforge.net/projects/andyyan-gsi/)** — LineageOS GSI builds ([XDA thread](https://forum.xda-developers.com/t/gsi-13-lineageos-20-trebledroid-based.4517345/))
- **[TrebleDroid / phhusson](https://github.com/TrebleDroid)** — the Treble GSI project
- **trinineba-oss** — the [UMIDIGI G7 Tab Pro TrebleDroid wiki page](https://github.com/TrebleDroid/treble_experimentations/wiki/UMIDIGI-G7-Tab-Pro), which solved the vbmeta/TEE mystery
- **LineageOS team**

If this helped you, please report your results (especially Bluetooth, GPS and SIM) in the [XDA thread](https://xdaforums.com/t/guide-gsi-lineageos-20-on-blackview-tab-18-mt6789-tested-working.4811872/).
