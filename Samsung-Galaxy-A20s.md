# Samsung Galaxy A20s

## Steps to install

1. All of the following information is for the Android 11 firmware (specifically kernel & vendor). So update your phone to Android 11 if you haven't already
2. Unlock the bootloader **(This will wipe all data so make sure to backup first)**
    * Connect to a Wi-Fi network
    * Enable developer options
    * In developer options, enable OEM unlocking
    * Boot into download mode
        * With the phone off, hold both volume keys and plug your device to a computer. Release the buttons once you see a blue screen
    * Long press volume up button for about 7 seconds then let go of it
    * Press volume up once to confirm bootloader unlocking process **(This will erase all the data in the phone)**
3. Download a GSI, make sure it's **ARM64 A/B**. Its file extension should be **".img"** if its a zip, tar or xz (whatever) it probably needs to be extracted.
4. Download an **[empty vbmeta](https://drive.google.com/file/d/16xBFnIqcYZd8N0zqdhIk8kd_Bi-Lbxw6/view?usp=sharing)** (to disable secure boot verification)
5. Boot into recovery mode (`adb reboot recovery` or turn on the phone holding the volume up & power key)
6. Press **factory reset**, **erase cache partition** and then **Reboot to bootloader**.
7. Flash the GSI and VBMETA using your preferred method:
    * **Heimdall (Windows/Linux)**: Boot into download mode & run `heimdall flash --SYSTEM <gsi.img> --VBMETA <vbmeta.img>`. Note that Heimdall on Windows might require you to install some drivers.
    * **Odin (Windows)**: Boot into download mode, rename the GSI to `system.img`, rename the VBMETA image to `vbmeta.img`, add both to a TAR file & flash it in the AP slot. Note that some versions of Odin might not work properly.

## Important
The bootloader of this device has a bug where it refuses to load modified **boot** or **recovery** partitions. If you ever plan on doing this (for example to install Magisk or TWRP), you need to "fix" the boot/recovery image first. [More information here](https://github.com/GalaxyA20s/A20s-Fix-Bootable-Image)

## Hardware support
### Android 13
| Component                 |      Comment                                              |
|---------------------------|-----------------------------------------------------------|
| Camera                    | Works                                                     |
| Speaker / Mic             | Works                                                     |
| Bluetooth                 | Works (and BT Audio works too)                            |
| WiFi                      | Works                                                     |
| SIM / Mobile Data / Voice | Works (To hear the other side in call you have to enable some setting under Phh Settings>Misc settings under telephony settings)                                                    |
| VoLTE                     | Not working, works in stock FW                            |
| Fingerprint               | Works                                                     |
| Offline Charging          | Untested                                                  |
| Fast Charging             | Works                                                     |
| Screen mirroring (Cast)   | Doesn't work                                              |
| SD Card                   | Works                                                     |
| MTP (Connection to PC via Cable) and other connection modes | Only options File Transfer and PTP don't work, USB Tethering and MIDI work properly                             |
| ADB (via Wi-Fi or USB)                          | Works                                                          |
| Other feature             | To be tested                                              |

Tested By: **InsertX2k** - On **SM-A207F/DS(EGY)**, Build Number - **A207FXXS5CWF1**

GSI Tested: [LineageOS 20.0 TD-Based](https://sourceforge.net/projects/andyyan-gsi/files/lineage-20-td/lineage-20.0-20241118-UNOFFICIAL-arm64_bvN-vndklite.img.gz/download) (arm64 a/b vndklite GSI)

----
### Android 14
| Component                 |      Comment                                              |
|---------------------------|-----------------------------------------------------------|
| Camera                    | Works                                                     |
| Speaker / Mic             | Works                                                     |
| Bluetooth                 | Works (and BT Audio works too)                            |
| WiFi                      | Works                                                     |
| SIM / Mobile Data / Voice | Untested                                                  |
| VoLTE                     | Not working, works in stock FW, Might work if you [create an overlay](https://github.com/TrebleDroid/treble_experimentations/wiki/How-to-create-an-overlay%3F)                                             |
| Fingerprint               | Works                                                     |
| Offline Charging          | Untested                                                  |
| Fast Charging             | Works                                                     |
| Screen mirroring (Cast)   | Doesn't work                                              |
| SD Card                   | Works                                                     |
| MTP (Connection to PC via Cable) and other connection modes | Only options File Transfer and PTP don't work, USB Tethering and MIDI work properly                             |
| ADB (via Wi-Fi or USB)                          | Works                                                          |
| Other feature             | To be tested                                              |

GSI tested: [android_14.0.0_r27 ci-20240226 TrebleDroid](https://github.com/TrebleDroid/treble_experimentations/releases/download/ci-20240226/system-td-arm64-ab-vndklite-vanilla.img.xz)

---
## Android 15

Unfortunately, not booting in Android 15 TrebleDroid GSI, this may get fixed in later updates of TD GSIs, but that's what I tested.

GSI tested: [android_15.0.0_r5 ci-20241218](https://github.com/TrebleDroid/treble_experimentations/releases/tag/ci-20241218)