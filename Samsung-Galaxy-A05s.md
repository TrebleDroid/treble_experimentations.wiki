# 📱 Samsung Galaxy A05s - a05s

## 📃 Steps to install
Refer to [this](https://t.me/a05s_updates/3).

Keep in mind that on binary 5 or newer, the touch screen does not work on regular TWRP. You'll need to use a mouse hooked up to a USB-C OTG adapter to navigate through the TWRP interface and enter fastboot mode. Once you're in fastboot mode, you can unplug the mouse from your phone and plug your phone into a PC.

Or you can alternatively install [this](https://github.com/galaxy-a05s/android_device_samsung_a05s/releases/download/TWRP-A057F-ARCHIVE/TWRP_4_Crypton.tar) custom build of TWRP by [@cd-Crypton](https://github.com/cd-Crypton).

## ⚙️ Hardware support

| Component                 | Status  | Comment                                                   |
|---------------------------|---------|-----------------------------------------------------------|
| Camera                    | ⚠️     | Partially works, 720p/1080p video capture is only 30 fps  |
| Speaker / Mic             | ✅     | Works                                                     |
| Bluetooth                 | ✅     | Works                                                     |
| WiFi                      | ✅     | Works                                                     |
| Tethering                 | ✅     | Works                                                     |
| SIM / Cellular            | ⚠️     | Partially works                                           |
| VoLTE/VoWiFi              | ❌     | Does not work                                             |
| Fingerprint               | ✅     | Works                                                     |
| Face recognition          | ✅     | Works                                                     |
| Offline Charging          | ⚠️     | Does not show percentage                                  |

Tested by:
- [@yuztra](https://github.com/yuztra), SM-A057F (XID), A057FXXS7CXJ2, on 2024-12-17
- [@kkgarfin](https://kkgarfin.carrd.co), SM-A057F (XTC), A057FXXS5CXH9, on 2024-12-21

## ℹ️ Additional Notes

- The status bar is terribly misaligned. On Evolution X GSIs from November 2024 or later, go to Phh Treble Settings -> Misc features and set the status bar start padding to 55 to fix the alignment. Use [Iconify](https://github.com/Mahmud0808/Iconify) to fix status bar alignment on other GSIs.
- While mobile data does work out of the box, you have to install FLOSS IMS to get voice calling and incoming SMS working. You won't get audio when voice calling on SIM2.
