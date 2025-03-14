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

| Component                 |      Comment                                              |
|---------------------------|-----------------------------------------------------------|
| Camera                    | Works                                                     |
| Speaker / Mic             | Works                                                     |
| Bluetooth                 | Works                                                     |
| WiFi                      | Works                                                     |
| Tethering                 | Works                                                     |
| SIM / Mobile Data / Voice | Works                                                     |
| VoLTE                     | Not tested                                                |
| Face recognition          | Not tested                                                |
| Offline Charging          | Works                                                     |
---

## ℹ️ Additional Notes
- GSI tested: [AndyYan's LineageOS 20.0](https://sourceforge.net/projects/andyyan-gsi/files/lineage-20-td/).
- The gallery app has some issues playing videos recorded with the camera app, though downloaded videos can be played smoothly. Not sure why is that. VLC works fine for both occasions.
- When the device is locked, incoming calls result in dialer app being black, with only the status bar visible. Alternative dialer apps such as Phone by Google work as intended.