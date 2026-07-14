# 📱 Samsung Galaxy A05s - a05s

## 📃 Steps to install
Refer to [this](https://t.me/a05s_updates/3). For the A057F model, if it's on binary 5 or newer **and** has an Ilitek touch screen, flash this [custom](https://t.me/samsung_a05s/1/17684?single) build of TWRP. Chipone touch screens are not currently supported at the time of writing.

On other models (A057G and A057M), you might need to use a mouse hooked up to a USB-C OTG adapter to navigate through the TWRP interface if the touch screen doesn't work on your phone. Once you're in fastboot mode, you can unplug the mouse from your phone and plug your phone into a PC.

You could also try this [Official Build of TWRP](https://twrp.me/samsung/a05s.html).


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
- [@v3ndable](https://github.com/v3ndable), SM-A057G (EUX), A057GXXS5CYA1, on 2026-05-13
- [@lucaserie](https://github.com/lucaserie), SM-A057G (EUX), A057GXXUADZB6, on 2026-07-14, _Rom : [LineageOS 22.2](https://sourceforge.net/projects/misterztr-gsi/files/LineageOS/Android%2015/LineageOS-22.2-20260105-GAPPS-EXT4-GSI.7z/download)_
## ℹ️ Additional Notes

- The status bar is terribly misaligned. On Evolution X GSIs from November 2024 or later, go to Phh Treble Settings -> Misc features and set the status bar start padding to 55 to fix the alignment. Use [Iconify](https://github.com/Mahmud0808/Iconify) to fix status bar alignment on other GSIs.
- While mobile data does work out of the box, you have to install FLOSS IMS to get voice calling and incoming SMS working. You won't get audio when voice calling on SIM2. Earpiece/Speakerphone audio might also not work out of the box during voice calls.
- A version of the open-source Qualcomm IMS is available as a Magisk [module](https://github.com/yuztra/yuztra/raw/cecdac78cba78abd9ae52cc01c008011ba9727b2/A05s_VoLTE_Fix_GSI.zip), however it doesn't work on certain GSIs.
- GSIs can only be flashed using fastboot/fastbootd to the system partition inside the super partition. (to verify)
- If in fastboot mode your phone isn't detected, try to install the Android USB Drivers with this [Tutorial](https://youtu.be/SmtXNn4Q5Jo) and this [website](https://developer.android.com/studio/run/win-usb?hl=en)
