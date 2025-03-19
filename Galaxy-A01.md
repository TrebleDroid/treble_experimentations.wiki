# 📱 Galaxy A01 - a01q
- System-as-root | arm_binder64
- Version tested: SM‐A015M/DS
## 📃 Steps to install

* Ensure you have latest official software
* Unlock Bootloader
* Flash [horoidrom's TWRP 3.7](https://androidfilehost.com/?fid=10620683726822064218) with Odin (AP)
* Reboot to recovery, wipe Data, Cache and Dalvik
* From recovery, select Reboot, Fastboot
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