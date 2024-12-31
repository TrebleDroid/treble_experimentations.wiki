# Tecno Spark 20
###### Also known as TECNO KJ5

###### Most of the GSIs work fine, but some may have different minor bugs

### Recommendations

- **[crDroid (Android 14)](https://github.com/ChonDoit/treble_superior_patches/releases/):**  

- **[DerpFest](https://github.com/KoysX/treble_DerpFest_GSI/releases):**

- **[Evolution X](https://github.com/mytja/treble_evo/releases):**  

- **[Breeze GSI](https://t.me/PixelExperienceGsi/227397):**  
  
---

### Decent Choices
- **[AOSP](https://github.com/ponces/treble_aosp/releases):**  

- **[iodéOS](https://gitlab.iode.tech/ota/release/-/tree/master/gsi):**  

- **[LineageOS (Light Version)](https://sourceforge.net/projects/andyyan-gsi/files/lineage-21-light/):**  

- **[LineageOS TD-based](https://sourceforge.net/projects/andyyan-gsi/files/lineage-21-td/):**  

- **[Voltage OS](https://github.com/cawilliamson/treble_voltage/releases/):**  

- **[LineageOS A15](https://github.com/MisterZtr/LineageOS_gsi/releases):**  

- **[Everest OS (Vanilla Only)](https://github.com/kaii-lb/treble_manifest/releases/tag/v1.3):**  

- **[Project Elixir 3.12](https://sourceforge.net/projects/project-elixir/files/thirteen/gsi/):**  
  *(Version 3.13 caused a bootloop for me;)*.

- **[Superior OS](https://github.com/ChonDoit/treble_superior_patches/releases/tag/A14):**  

---

### Not Recommended
- **[Rising OS](https://sourceforge.net/projects/risingos-official/files/5.x/):**  
  Buggy with minor bugs

- **[Project Matrix](https://github.com/ChonDoit/treble_matrixx_patches/releases/tag/A14):**  
  Has issues with SIM detection, making it impractical for daily use.

---

### Pre-requisites

**Warning**: You need to have the bootloader unlocked before proceeding with the following steps.

---

### Installation Instructions

* Reboot into fastboot mode:
    ```
    $ adb reboot fastboot
    ```
* Re-flash the stock `vbmeta.img` / [google one](https://dl.google.com/developers/android/qt/images/gsi/vbmeta.img) with verification disabled:
    ```
    $ fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img
    ```
* Empty out logical partitions used by the stock ROM to free some space:
    ```
    $ fastboot delete-logical-partition product
	$ fastboot delete-logical-partition system_ext
    ```
* Flash the system image with the GSI build you want to put on:
    ```
    $ fastboot flash system gsi.img
    ```

---

## Hardware support
   
| Component                 |      Comment                                                       |
|---------------------------|--------------------------------------------------------------------|
| Camera                    | Working                                                            |
| Speaker / Mic             | Working                                                            |
| Bluetooth                 | Working                                                            |
| WiFi                      | Working                                                            |
| SIM / Mobile Data / Voice | Working                                                            |
| VoLTE                     | Working                                                            |
| Fingerprint               | Working                                                            |
| NFC                       | Not Available                                                      |
| Offline Charging          | Not Available                                                      |
---  
   
## Tweaks
### Enable VoLTE
- Go to Settings -> Phh Treble Settings -> IMS features -> Click "Create IMS APN"
- Go to Settings -> Phh Treble Settings -> IMS features -> Install IMS APK for MediaTek S Vendor
- Go to Settings -> Phh Treble Settings -> IMS features -> turn on "Request IMS Network"
- Go to Settings -> Phh Treble Settings -> IMS features -> turn on "Force the presence of 4G Calling setting"
then reboot

---
   
## Tested By:
* [JohnDrwxzPH](https://github.com/JohnDrwxzPH)