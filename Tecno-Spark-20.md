# Tecno Spark 20
###### also known as TECNO KJ5



### Recommendations
- **[Evolution X](https://github.com/mytja/treble_evo/releases):**  
  Smooth performance with almost no bugs. Features a "circle to search," making it highly recommended.

- **[crDroid (Android 14)](https://github.com/ChonDoit/treble_superior_patches/releases/tag/A14):**  
  Highly stable and smooth, offering a reliable experience.
  
---

### Decent Choices
- **[AOSP](https://github.com/ponces/treble_aosp/releases):**  
  A good option with a solid and stable performance.

- **[iodéOS](https://gitlab.iode.tech/ota/release/-/tree/master/gsi):**  
  Decent smoothness paired with privacy-focused features for users who prioritize data protection.

- **[LineageOS (Light Version)](https://sourceforge.net/projects/andyyan-gsi/files/lineage-21-light/):**  
  Offers a lightweight and smooth experience.

- **[LineageOS TD-based](https://sourceforge.net/projects/andyyan-gsi/files/lineage-21-td/):**  
  Offers a lightweight and smooth experience with a well-balanced feature set.

- **[Voltage OS](https://github.com/cawilliamson/treble_voltage/releases/):**  
  Provides decent smoothness and good performance.
  
- **[Breeze GSI](https://t.me/PixelExperienceGsi/227397):**  
  Moderate performance, not ideal for users seeking top-tier smoothness.

- **[LineageOS A15](https://github.com/MisterZtr/LineageOS_gsi/releases):**  
   Offers a lightweight and smooth experience.

- **[Everest OS (Vanilla Only)](https://github.com/kaii-lb/treble_manifest/releases/tag/v1.3):**  
  A smooth option with minor bugs to watch out for.

- **[Project Elixir 3.12](https://sourceforge.net/projects/project-elixir/files/thirteen/gsi/):**  
  Stable but with minor bugs. *(Version 3.13 caused a bootloop for me;)*.

- **[Superior OS](https://github.com/ChonDoit/treble_superior_patches/releases/tag/A14):**  
  Smooth but comes with a few bugs.

---

### Not Recommended
- **[Rising OS](https://sourceforge.net/projects/risingos-official/files/5.x/):**  
  Buggy.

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
Go to Settings -> Phh Treble Settings -> Misc -> Install IMS APK for MediaTek S Vendor
then reboot

---
   
## Tested By:
* [JohnDrwxzPH](https://github.com/JohnDrwxzPH)