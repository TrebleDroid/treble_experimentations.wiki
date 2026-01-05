# 📱 Samsung Galaxy A01 - a01q
- System-as-root | arm_binder64
- Version tested: SM‐A015M/DS
- Please read this page in its entirety before attempting any of the steps
## 📃 Steps to install

* Ensure you have the latest official software
* Unlock Bootloader
* Flash [horoidrom's TWRP 3.7](https://androidfilehost.com/?fid=10620683726822064218) with Odin (AP)
* Reboot to recovery, select 'Wipe' -> 'Format Data' -> 'yes'
* Download Multidisabler from [this XDA thread](https://xdaforums.com/t/pie-10-11-system-as-root-multidisabler-disables-encryption-vaultkeeper-auto-flash-of-stock-recovery-proca-wsm-cass-etc.3919714/). If you want to keep encryption, download [this](https://github.com/SolidHal/multidisabler-samsung-keep-encryption/releases) instead
* Now flash it onto your device with adb sideload: `adb sideload /path/to/multidisabler-samsung-3.1.zip `
* Select 'Wipe' and format data again
* Wipe Data, Cache and Dalvik (Factory Reset)
* Select 'Reboot' -> 'Fastboot'
* Erase system: `fastboot erase system`
* Delete product: `fastboot delete-logical-partition product`
* Flash GSI: `fastboot flash system /path/to/your/system.img`
* Reboot to system

## ⚙️ Hardware support
| Component                 | Status |      Comment                                              |
|---------------------------|--------|-----------------------------------------------------------|
| Camera                    | ✅    |                                                           |
| Speaker / Mic             | ✅    |                                                           |
| SIM / Mobile Data / Voice | ✅    |                                                           |
| Bluetooth                 | ✅    | If you enable System Wide BT HAL                          |
| WiFi                      | ✅    |                                                           |
| Thetering                 | ✅    |                                                           |
| VoLTE                     | ❔     | Not tested                                                |
| Face recognition          | ❔     | Not tested                                                |
| Offline Charging          | ⚠️    | Works but screen stays awake                              |


## ℹ️ Additional Notes
- GSI tested: [AndyYan's LineageOS 21.0](https://sourceforge.net/projects/andyyan-gsi/files/lineage-21-td/)
- [More stuff on the A01/M01](https://t.me/samsung_galaxy_m01_a01_m11_a11/108) (Telegram Link)