# Samsung Galaxy A20s
A budget A-Series Android smartphone manufactured by Samsung in Late 2019 running on the msm8953 platform (with Snapdragon 450 CPU, Adreno 506 GPU), and three variants (3/32GB, 4/64GB, 2/32GB) for RAM/Storage, and 3 models depending on your region (SM-A207F, SM-A207M, SM-A2070).


## Steps to install

1. All of the following information applies only to devices with the Android 11 firmware. So update yours to Android 11 if needed.
2. Unlock the bootloader **(This will wipe all data so make sure to backup first)**
    * Make sure the phone is connected to internet
    * Enable developer options
    * In developer options, enable OEM unlocking
    * Boot into download mode
        * With the phone off, hold both volume keys and plug your device to a computer. Release the buttons once you see a blue screen
    * Hold Volume Up for about 7 seconds then let go of it
    * Press volume up once to confirm bootloader unlocking process **(This will erase all the data in the phone)**
3. Download a GSI, make sure it's **ARM64 A/B**. Its file extension should be **".img"** if its a zip, tar or xz (whatever) it probably needs to be extracted. Try the vndklite/non-vndklite variant. If one doesn't boot, try the other one.
4. Download an **[empty vbmeta](https://drive.google.com/file/d/16xBFnIqcYZd8N0zqdhIk8kd_Bi-Lbxw6/view?usp=sharing)** (to disable secure boot verification)
5. Boot into recovery mode (`adb reboot recovery` or turn on the phone holding the volume up & power key)
6. Press **factory reset**, **erase cache partition** and then **Reboot to bootloader** (to boot into download mode).
7. With the device in download mode, flash the GSI and VBMETA using your preferred method:
    * **Heimdall (Windows/Linux)**: Run `heimdall flash --SYSTEM <gsi.img> --VBMETA <vbmeta.img>`. Note that Heimdall on Windows might require you to install some drivers.
    * **Odin (Windows)**: Rename the GSI to `system.img.ext4`, rename the VBMETA image to `vbmeta.img`, add both to a TAR file & flash it in the AP slot. Note that some versions of Odin might not work properly.

## Important
The bootloader of this device has a bug where it refuses to load modified **boot** or **recovery** partitions. If you ever plan on modifying them (for example to install Magisk or TWRP), you need to "fix" the boot/recovery image first. [More information here](https://github.com/GalaxyA20s/A20s-Fix-Bootable-Image)

## Hardware support
### Android 13
| Component                 |      Comment                                              |
|---------------------------|-----------------------------------------------------------|
| Camera                    | Works (but auxiliary cameras aren't exposed so apps can't use them)********                                                     |
| Speaker / Mic             | Works                                                     |
| Bluetooth                 | Works (and BT Audio works too)*                            |
| Wi-Fi                     | Works (and Hotspot works too)                             |
| Wi-Fi Direct              | Doesn't work                                              |
| SIM / Mobile Data / Voice | Works (Voice only works for SIM 1)***                                                     |
| VoLTE / VoWiFi            | Not working, works in stock OS                            |
| Fingerprint               | Works                                                     |
| Offline Charging          | Works******                                                     |
| Fast Charging             | Works****                                                     |
| Screen mirroring (Cast)   | Doesn't work*******                                              |
| SD Card                   | Works                                                     |
| MTP (Connection to PC via Cable) and other connection modes | Only options File Transfer and PTP don't work, USB Tethering and MIDI work properly**                             |
| ADB (via Wi-Fi or USB)                          | Works                                                          |
| Other feature             | To be tested                                              |

*-Bluetooth file transfer works ONLY if you are sending or receiving files from a device with bluetooth version newer than 2.0, and connecting to more than one device at once can cause bluetooth to become buggy, the only solution to this issue is to flash the [custom kernel](https://github.com/GalaxyA20s/android_kernel_samsung_a20s/releases/latest) and use a GSI that reports the correct device model (**SM-A207F**) or modify props in the file `build.prop` to reflect the correct device model.

**-MTP works on a modified kernel with [this patch](https://github.com/GalaxyA20s/android_kernel_samsung_a20s/commit/2c4a2487a2d3abf50b9206ad792bb4492e3c5382) and [this patch](https://github.com/GalaxyA20s/android_kernel_samsung_a20s/commit/5f4f599a475c77cd5aadbca8d234acbf3dcb1ec1) and a magisk module that [reverts this patch](https://github.com/TrebleDroid/device_phh_treble/commit/60b9a5c81d602c853e5b4d62d02c8409b21f0d63)

***-In-call audio functionality depends on the GSI, the one linked below is tested to have call audio working just fine.

***-You may need to enable the option to **automatically restart RIL** in **Phh-treble settings** if the in-call Audio is broken after a very long system uptime, Also, **PhhTreble GSIs have a bug (specific to Samsung devices) where the incall audio for SIM 2 isn't working**, and if you are using Dual SIMs, you will not be able to hear any audio in calls made by SIM 2, this issue can be fixed by [flashing this Magisk module](https://github.com/InsertX2k/a14gsifixesa20s/releases/latest), and granting the app (DS InCall Audio Service) Phone permissions, then opening the launcher icon, and stopping then starting the service.

***-For Mobile Data, This phone (or the GSI) currently has a bug when using 4G (LTE) as the connection mode where it fails to access internet and causes the phone to excessively overheat, this can be fixed by enabling the option to **restart qcrild on boot** in PhhTreble Settings app.

****-The functionality of Fast Charging while booted into the system is dependent upon the GSI you are running, but you can try to flash [the custom kernel](https://github.com/GalaxyA20s/android_kernel_samsung_a20s/releases/latest), it may fix your problem.

******-Some GSIs have buggy or broken Offline Charging, but that's pretty rare as most GSIs I have tested have Offline Charging working just fine.

*******-Screen Mirroring (Cast) feature can be enabled on AOSP-based GSIs by setting the prop `persist.debug.wfd.enable=1` in the `build.prop` file, but since Wi-Fi Direct doesn't work, this will only enable Cast but it will not make it work.

********-Auxiliary cameras are hidden to the Android's Camera HAL by default on non-stock firmware, this is the default behavior of stock vendor, You need to set property `vendor.gsi.test` to `0` to force the vendor to expose them.

Tested By: **InsertX2k** - On **SM-A207F/DS(EGY)**, Build Number - **A207FXXS5CWF1**

GSI Tested: [Pixel Experience Plus 2025-06-22 Android 13](https://github.com/ChonDoit/treble_peplus_patches/releases/download/v20250621/PE-Plus_A13-RO-arm64-bgN-slim_20250621.img.xz) (arm64 A/B, Slim, No SuperUser, and with Gapps installed)

----
### Android 14
**Note**: Android 14 QPR2 and QPR3 GSIs don't boot. This is probably caused by the same issue preventing Android 15 from booting (more info below)
| Component                 |      Comment                                              |
|---------------------------|-----------------------------------------------------------|
| Camera                    | Works (but auxiliary cameras aren't exposed so apps can't use them)****                                                     |
| Speaker / Mic             | Works                                                     |
| Bluetooth                 | Works (and BT Audio works too)                            |
| WiFi                      | Works                                                     |
| SIM / Mobile Data / Voice | Works (Voice only works for SIM 1)***                                                  |
| VoLTE                     | Not working, works in stock FW                            |
| Fingerprint               | Works                                                     |
| Offline Charging          | Untested                                                  |
| Fast Charging             | Works*                                                     |
| Screen mirroring (Cast)   | Doesn't work                                              |
| SD Card                   | Works                                                     |
| MTP (Connection to PC via Cable) and other connection modes | Only options File Transfer and PTP don't work, USB Tethering and MIDI work properly**                             |
| ADB (via Wi-Fi or USB)                          | Works                                                          |
| Other feature             | To be tested                                              |

*-Fast Charging on most GSIs require the SELinux mode of the kernel to be Permissive to work properly.

**-Can be fixed using the solution in Android 13 info.

***-Can be fixed using the Magisk module and the solution shown in Android 13 info.

****-Auxiliary cameras are hidden to the Android's Camera HAL by default on non-stock firmware, this is the default behavior of stock vendor, You need to set property `vendor.gsi.test` to `0` to force the vendor to expose them.

**Pretty much all notes of Android 13 apply to Android 14 too.**

GSI tested: [android_14.0.0_r27 ci-20240226 TrebleDroid](https://github.com/TrebleDroid/treble_experimentations/releases/download/ci-20240226/system-td-arm64-ab-vndklite-vanilla.img.xz)

---
## Android 15
To boot Android 15 GSIs you need a modified kernel with a fix & permissive SELinux, like [this one](https://github.com/GalaxyA20s/android_kernel_samsung_a20s/releases).

| Component                 |      Works?                                                                                  |
|---------------------------|----------------------------------------------------------------------------------------------|
| SIM / Mobile Data / Voice / SMS | Yes (Voice only works for SIM 1)*                                                                                   |
| VoLTE / VoWiFi            | No. Tried PHH's FLOSS IMS but didn't manage to get it to work                                |
| WiFi / Hotspot            | Yes                                                                                          |
| Bluetooth / BT Tethering  | Turns on, but didn't test it yet                                                             |
| USB Tethering             | Yes                                                                                          |
| GPS                       | Yes                                                                                          |
| Camera / Flashlight       | Yes, but ultrawide & depth cameras aren't exposed so apps can't detect them**                  |
| Speaker / Mic             | Yes                                                                                          |
| Headphones                | Yes                                                                                          |
| Fingerprint               | No                                                                                           |
| SD Card                   | Not tested                                                                                   |
| ADB / MTP / PTP / MIDI    | ADB works. MTP and other modes don't.                                                        |
| Offline Charging          | No                                                                                           |

GSI tested: [android_15.0.0_r9 ci-20250117](https://github.com/TrebleDroid/treble_experimentations/releases/tag/ci-20250117) on an A207M/DS with permissive SELinux

*,**-These bugs can be fixed using the Magisk module and steps shown in Android 13 info.

**Note:** r26 builds don't boot due to an issue.

---
## Android 16
To boot Android 16 GSIs you need a kernel with permissive SELinux, like [this one](https://github.com/GalaxyA20s/android_kernel_samsung_a20s/releases).

| Component                 |      Works?                                                                                  |
|---------------------------|----------------------------------------------------------------------------------------------|
| SIM / Mobile Data / Voice / SMS | Not tested (Voice only works for SIM 1)*                                                                             |
| VoLTE / VoWiFi            | Not tested                                                                                   |
| WiFi / Hotspot            | WiFi works. Hotspot not tested                                                               |
| Bluetooth / BT Tethering  | Tried a BT speaker & BT Tethering. Both seem to work fine                                    |
| USB Tethering             | Yes                                                                                          |
| GPS                       | Yes                                                                                          |
| Camera / Flashlight       | Yes, but ultrawide & depth cameras aren't exposed so apps can't detect them**                  |
| Speaker / Mic             | Yes                                                                                          |
| Headphones                | Yes                                                                                          |
| Fingerprint               | No                                                                                           |
| SD Card                   | Yes                                                                                          |
| ADB / MTP / PTP / MIDI    | ADB works. MTP and other modes don't.                                                        |
| Offline Charging          | Yes

*,**-These issues can be fixed using the Magisk module and steps shown in Android 13 info.

GSI tested: [android_16.0.0_r1 ci-20250617](https://github.com/TrebleDroid/treble_experimentations/releases/tag/ci-20250617) (`system-td-arm64-vanilla.img.xz`) on an A207M/DS with permissive SELinux 


