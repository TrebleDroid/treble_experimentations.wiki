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

* Go to fastbootd on your tablet using your computer's Terminal/Command Prompt/PowerShell:
- From tablet's system (with USB debugging enabled): `adb reboot fastboot`
- From tablet's bootloader: `fastboot reboot fastboot`
* If there isn't enough space in super partition, delete product partition according to your active slot (A or B):
- Slot A active: `fastboot delete-logical-partition product_a`
- Slot B active: `fastboot delete-logical-partition product_b`
* Flash GSI system: `fastboot flash system system-arm64_ab-gapps.img`
* Go to recovery mode: `fastboot reboot recovery`
* On your tablet screen: Select "Advanced options" and click Power button
* Select "Restore factory settings" to delete data and metadata and click Power button.
* Reboot to the tablet's system: selecting "Advanced Options" and then "Restart to operating system".

## ⚙️ Hardware support

| Component                       | Status |      Comment |
|---------------------------------|--------|-----------------------------------------------------------|
| FM radio                        | ❌    | There's no preinstalled app |
| Correct Battery capacity        | ❌    | Kernel profile is 2946 mAh while the correct profile is 4000 mAh |
| RCS chats                       | ❌    | Google Messages says: "Not supported, your device does not meet security requirements" |
| MicroSD card                    | ❔    | Untested |
| Headphone jack                  | ❔    | Untested |
| Sensors                         | ❔ | Untested |
| Regular speaker                 | ✅    |         |
| Phone speaker                   | ✅    | Enable "Disable Voice Call in route" on Treble Settings to make calls work properly |
| VoLTE                           | ✅    | To make VoLTE work, install IMS APK for MediaTek on Treble Settings, enable "Request IMS network", enable "Force the presence of 4G Calling setting" and restart your device. |
| GNSS                            | ✅    | I'm not so sure |
| SMS and MMS                     | ✅    |         |
| Camera                          | ✅    |         |
| Microphone                      | ✅    |         |
| Single SIM                      | ✅    |         |
| Mobile data                     | ✅    |         |
| Bluetooth                       | ✅    |         |
| Wi-Fi 2.4GHz, 5GHz and WPA3/SAE | ✅    |         |

Tested By: ruanv0 - ML_SO0V_M8_4G(Brazil), LineageOS 21.0  (Andy Yan) and 23.0 (Doze-off) @ 2025-10-20

## ⚙️ Working GSIs

| Maintainer      | System version |
|---------------------------|------------------|
| Doze-off                  | LineageOS 23.0 with GAPPS             |
| TrebleDroid Builders      | Android 15 (vanilla, no GAPPS) |
| Andy Yan                  | LineageOS 21.0 pre-QPR2 TD with GAPPS |
| Andy Yan                  | LineageOS 21.0 TD with GAPPS |

## ℹ️ Additional Notes

- Expect a lot of lags and softwares shutdowns due to low SoC processing capacity and low RAM memory.
- To make VoLTE work, install IMS APK for MediaTek on Treble Settings, enable "Request IMS network", enable "Force the presence of 4G Calling setting" and restart your device.
- Enable "Disable Voice Call in route" on Treble Settings to make calls work properly.

## 📷 Screenshots
#### LineageOS 23.0 (Doze-off) lockscreen
![1000060910](https://github.com/user-attachments/assets/0d7b474c-79ef-42ac-974e-20cee763ff1a)

#### Device information on Settings screenshot
<img alt="1000060911" src="https://github.com/user-attachments/assets/93bea973-5d4d-4358-adcd-84f0a854257b" />

#### SMS/MMS testing
<img alt="1000061055" src="https://github.com/user-attachments/assets/38eddcf4-2968-4897-a1e4-431d35e0ef37" />

![1000061053](https://github.com/user-attachments/assets/202c2aa9-134c-47b7-9613-e66cfd934037)
