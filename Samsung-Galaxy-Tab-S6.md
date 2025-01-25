# 📱 Samsung Galaxy Tab S6 - gts6l
**Tested device:** Samsung Galaxy Tab S6 SM-T865 - gts6l
- **Architecture**: ARM64
- **VNDK Support**: VNDK Lite
- **System Type**: System-as-root

## 📃 Steps to install

**Note:** Use it at your own risk! I nearly bricked it, so be careful!

- **Firmware:** Be sure to have at the latest firmware installed on the device. If not, flash the latest firmware using Odin. 

- **Unlock Bootloader:** Enable Developer Options & OEM Unlocking in Settings. Turn off the device, then hold Volume Up + Volume Down while being connecting to a PC to enter Download Mode and select the unlock option.

- **Flash TWRP & vbmeta:** Boot into Download Mode and open Odin. Add the latest TWRP image in the AP slot and vbmeta.tar in the CP slot, then flash.

- **Install LineageOS:** Boot directly into TWRP, wipe Dalvik Cache and Cache in the Advanced menu, then format Data. Transfer the system.img to a USB flash drive or an SD card, then go to the Install menu, select the image, and wait for the installation to complete. After that, reboot to finish the installation.

## ⚙️ Hardware support

| Component                 | Status |      Comment                                              |
|---------------------------|--------|-----------------------------------------------------------|
| Camera                    | ✅    | Working                                   |
| Speaker / Mic             | ⚠️    | Bottom speakers working, top speakers doesn't                                  |
| SIM / Mobile Data / Voice | ❔    | Reported working, untested                                         |
| VoLTE | ❔    | Reported working, untested                                         |
| Wi-Fi                     | ✅    | Working                                      |
| Bluetooth                 | ✅    | Working  |
| Hardware Buttons          | ✅    | Working |
| S-Pen                     | ⚠️    | Working, Side button cannot be used |
| Fingerprint               | ❔    | Reported working |
| Offline Charging              | ✅    | Working |


Tested By: [roffiervalj](https://github.com/roffiervalj) - SM-T865 OXM, T865XXU6DXE2 @ 25-01-2025

## ℹ️ Additional Notes

- When flashing new firmware, you will need to enable Developer Options **and** Wi-Fi to successfully flash TWRP, otherwise Odin will throw an error!
- I used an Unofficial [LineageOS 15.1 GSI](https://github.com/MisterZtr/LineageOS_gsi) for testing. 
- Better tutorials can be found on [XDA Forums](https://xdaforums.com/c/samsung-galaxy-tab-s6.9128/)

***

Template created by @zguithues and @hackintosh5