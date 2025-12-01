# 📱 Multilaser M8 4G - ML_SO0V_M8_4G
<!-- e.g. Google Pixel 6a - bluejay -->

## Treble Info

| Property                   | Value                    |
|----------------------------|--------------------------|
| VNDK version               | 31.0   |
| Linker namespace isolation | VNDK is not in lite mode |
| CPU architecture           | ARM64                    |
| System-as-root             | Yes    |
| Dynamic partitions         | Yes    |

## Device Info

| Component                  | Value                    |
|----------------------------|--------------------------|
| SoC                        | MediaTek Helio P22        |
| RAM Memory                 | 2 GB                              |
| Internal storage           | 32 GB                    |
| Screen resolution          | 1280 x 800              |
| Screen size                | 108 mm x 172 mm           |

## 📃 Steps to install

1. Your tablet's bootloader must be unlocked.
2. Go to fastbootd on your tablet using your computer's Terminal/Command Prompt/PowerShell:

2.1. From tablet's system (with USB debugging enabled): `adb reboot fastboot`

2.2. From tablet's bootloader: `fastboot reboot fastboot`

<img max-width="80%" alt="Multilaser M8 4G SO0V fastbootd" src="https://github.com/user-attachments/assets/46deafb8-1154-40fe-9433-a01cb0d66b35" />

3. If there isn't enough space in super partition, delete product logical partition according to your active slot (A or B):

3.1. Slot A active: `fastboot delete-logical-partition product_a`

3.2. Slot B active: `fastboot delete-logical-partition product_b`

4. Flash GSI system: `fastboot flash system system-arm64_ab-gapps.img`
5. Go to recovery mode: `fastboot reboot recovery`

<img max-width="80%" alt="Multilaser M8 4G SO0V recovery mode" src="https://github.com/user-attachments/assets/b47e3675-7872-42c7-a0b0-f7d493614da1" />

6. On your tablet screen: Select "Advanced options" and click Power button

<img max-width="80%" alt="Multilaser M8 4G SO0V advanced options on recovery mode" src="https://github.com/user-attachments/assets/74640294-7765-477b-9b14-282748a02dd8" />

7. Select "Restore factory settings" to delete data and metadata and click Power button. Messages of wiping data and metadata will appear at the bottom of the screen.
8. Reboot to the tablet's system: selecting "Advanced Options" and then "Restart to operating system".

<img max-width="80%" alt="Flashing GSI using fastboot on Windows 10" src="https://github.com/user-attachments/assets/0486cd3c-53ea-42c4-92fe-96391ef3fe98" />
<img max-width="80%" alt="Flashing GSI using fastboot on Linux Mint XFCE" src="https://github.com/user-attachments/assets/95be4996-adb2-441e-a4c3-62a04356a4e1" />

## ⚙️ Hardware support

| Component                           | Status |      Comment |
|-------------------------------------|--------|-----------------------------------------------------------|
| Correct Battery capacity            | ❌    | Kernel profile is 2946 mAh while the correct profile is 4000 mAh |
| RCS chats                           | ❌    | Google Messages says: "Not supported, your device does not meet security requirements" |
| FM radio                            | ❔    | There's no preinstalled app |
| MicroSD card                        | ❔    | Untested |
| Headphone jack                      | ✅   | ⚠️The headphones play simultaneously with the tablet's speaker |
| Regular speaker                     | ✅    |         |
| Phone speaker                       | ✅    | Enable "Disable Voice Call in route" on Treble Settings to make calls work properly |
| VoLTE                               | ✅    | To make VoLTE work, install IMS APK for MediaTek on Treble Settings, enable "Request IMS network", enable "Force the presence of 4G Calling setting" and restart your device. |
| Accelerometer and Proximity sensors | ✅ | For me, they work like the same as stock OS |
| GNSS                                | ✅    |         |
| SMS and MMS                         | ✅    |         |
| Camera                              | ✅    |         |
| Microphone                          | ✅    |         |
| Single SIM                          | ✅    |         |
| Mobile data                         | ✅    |         |
| Bluetooth                           | ✅    |         |
| Wi-Fi 2.4GHz, 5GHz and WPA3/SAE     | ✅    |         |

Tested By: ruanv0 - ML_SO0V_M8_4G(Brazil), LineageOS 20.0 (Andy Yan), 21.0 (Andy Yan) and 23.0 (Doze-off) @ 2025-11-30

## ⚙️ Working GSIs

| Maintainer           | System version |
|----------------------|------------------|
| Andy Yan             | [LineageOS 20.0 TD (TrebleDroid) with GApps](https://sourceforge.net/projects/andyyan-gsi/files/lineage-20-td/) |
| Andy Yan             | [LineageOS 21.0 pre-QPR2 TD (TrebleDroid) with GApps](https://sourceforge.net/projects/andyyan-gsi/files/lineage-21-pre-qpr2-td/) |
| Andy Yan             | [LineageOS 21.0 TD (TrebleDroid) with GApps](https://sourceforge.net/projects/andyyan-gsi/files/lineage-21-td/) |
| TrebleDroid Builders | [Android 15 (vanilla, no GApps)](https://github.com/TrebleDroid/treble_experimentations) |
| Doze-off             | [LineageOS 23.0 with GApps](https://github.com/Doze-off/lineage_treble) |

## ℹ️ Additional Notes

- Expect a lot of lags and softwares shutdowns due to low SoC processing capacity and low RAM memory.
- To make VoLTE work, install IMS APK for MediaTek on Treble Settings, enable "Request IMS network", enable "Force the presence of 4G Calling setting" and restart your device.
- Enable "Disable Voice Call in route" on Treble Settings to make calls work properly.
- The headphones play simultaneously with the tablet's speaker.

## 📷 Screenshots
#### LineageOS 23.0 (Doze-off) lockscreen
<img alt="LineageOS 23.0 GSI (Doze-off) running on a Multilaser tablet" src="https://github.com/user-attachments/assets/4ad60d8c-e1f5-4953-942e-452fce93aa0f" />

#### Device information on Settings screenshot
<img max-height="80%" alt="Using LineageOS 23.0 on a Multilaser tablet: Settings > About device > Android version" src="https://github.com/user-attachments/assets/b541e6aa-8221-4120-abc8-ac96f7676651" />

#### SMS/MMS testing

| Sending SMS and MMS on a GSI | Normal phone receiving my messages |
| ------- | ------- |
| ![Sending SMS and MMS on a GSI](https://github.com/user-attachments/assets/38eddcf4-2968-4897-a1e4-431d35e0ef37) | ![Normal phone receiving my messages](https://github.com/user-attachments/assets/9a1bec39-a731-4ec0-b6aa-8c5d4f3f7dcb) |
