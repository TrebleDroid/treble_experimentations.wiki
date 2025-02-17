# Infinix Hot 30 (X6831)

Works as expected.

## Steps to install

* Unlock bootloader
* Disable verification and AVB by flashing stock vbmeta.
    ```
    fastboot --disable-verification --disable-verity flash vbmeta vbmeta.img
    ```
* Enter fastbootd

    ```
    adb reboot fastboot
    ```

    or

    ```
    fastboot reboot fastboot
    ```

* Remove product and system_ext partitions

    ```
    fastboot delete-logical-partition product
    fastboot delete-logical-partition system_ext
    ```

* Flash the GSI

    ```
    fastboot flash system system.img
    ```

* Wipe data

    ```
    fastboot -w
    ```

* Reboot the device 
* Factory reset (if showing error)

### Installing Overlay

The current TD based GSI builds doesn't include the overlay for Infinix Hot 30 (X6831) by default. To install the overlay install this module:

[Infinix.Hot.30.Overlay.zip](https://github.com/fluentmoheshwar/infinixhot30overlay/releases/download/v1.0/Infinix.Hot.30.Overlay.zip)

Use as a [Magisk](https://github.com/topjohnwu/Magisk) Module.

**WARNING: The system won't work properly if the overlay isn't installed.**

### Hardware Support

| Component                 | Comment                                                  |
|---------------------------|----------------------------------------------------------|
| Camera                    | Works                                                    |
| Speaker / Mic             | Works                                                    |
| Headphone                 | Works                                                    |
| USB DAC                   | Untested                                                 |
| USB OTG                   | Untested                                                 |
| GPS                       | Works                                                    |
| Bluetooth                 | Works                                                    |
| NFC                       | Works                                                    |
| WiFi                      | Works                                                    |
| SIM / Mobile Data / Voice | Works                                                    |
| Tethering                 | Works                                                    |
| Proximity Sensor          | Works                                                    |
| Accelerometer / Gyroscope | Works                                                    |
| VoLTE                     | Works with "IMS features / Install IMS APK for MediaTek R+ vendor / |
|                           | Force presence of 4G calling / Re-toggle VoLTE in SIM settings" |
| RCS Message               | Works                                                    |
| Fingerprint               | Works                                                    |
| Brightness                | Works                                                    |
| Auto Brightness           | Works                                                    |
| Offline Charging          | Works                                                    |
| Fast Charging             | Works                                                    |
| Display Refreshing Rate   | Supports 60Hz/90Hz with "Misc features / Force FPS"      |
|                           | Enable "Dynamic FPS" for dynamic switching               |
| Double Tap To Wake        | Works                                                    |
| Vibration                 | Works                                                    |

---

**Tested By:**
- [fluentmoheshwar](https://github.com/fluentmoheshwar) - Infinix Hot 30 (X6831) - [Evolution X 10.2 - 2025-01-18](https://github.com/mytja/treble_evo/releases/tag/20250118)
- [fluentmoheshwar](https://github.com/fluentmoheshwar) - Infinix Hot 30 (X6831) - [Evolution X 9.7 - 2024-12-26](https://github.com/mytja/treble_evo/releases/tag/20241226)
- [fluentmoheshwar](https://github.com/fluentmoheshwar) - Infinix Hot 30 (X6831) - [LineageOS 21 TD-based](https://sourceforge.net/projects/andyyan-gsi/files/lineage-21-td/lineage-21.0-20250125-UNOFFICIAL-arm64_bgN-signed.img.gz/download)
- [fluentmoheshwar](https://github.com/fluentmoheshwar) - Infinix Hot 30 (X6831) - [Phh' GSI - android_15.0.0_r9 ci-20250117](https://github.com/TrebleDroid/treble_experimentations/releases/tag/ci-20250117)