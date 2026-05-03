### Samsung Galaxy A02 - a02

***

- VNDK version: 30.0
- VNDK is not in lite mode
- System as Root: enabled
- A only
- Dynamic Partitions: Enabled
- arm32/binder64

***

**Steps to install**

You can follow this guide [here](https://xdaforums.com/t/system-unofficial-lineageos-19-1-for-galaxy-a02-mediatek.4745966/) to install a GSI (replace the GSI on the post with your preferred one). If you don't have a PC but you have another Android phone with OTG support, there are alternatives:
- Eros Flash Tool (Odin): https://github.com/Gabriel2392/ErosFlashTool
- Bugjaeger (fastboot): https://play.google.com/store/apps/details?id=eu.sisik.hackendebug&hl=en

***

**Hardware support**

Everything works as normal with full functionality from the stock firmware except bugs:

- Mobile data
- MMS
- Bluetooth (if it doesn't work, select Mediatek in Misc features, Bluetooth workarounds)
- Offline charging (depends on the GSI)
- Touch (doesn't work after turning off the screen)
- Light sensor (doesn't show auto-brightness in settings)
- Proximity (if it doesn't work, enable extra sensors in Samsung features)
- Brightness (sometimes jumps or stuck)
- Macro camera (depends on the GSI)
- MTP 
- GPU (CPU rendering by default even after enabling Mediatek rendering fixes)
- MTK spamming power 6 in logcat

Untested: Jack, PTP, USB tethering

***

Tested by: arimotofu - SM-A022F, Android 11, 21/4/2026

GSIs tested:
- [lineage-18.1-20240121-UNOFFICIAL-a64_bvS](https://sourceforge.net/projects/andyyan-gsi/files/lineage-18.x/lineage-18.1-20240121-UNOFFICIAL-a64_bvS.img.xz/download)
- [lineage-19.1-20250606-UNOFFICIAL-a64_bgN-vndklite-signed](https://sourceforge.net/projects/andyyan-gsi/files/lineage-19.x/lineage-19.1-20250606-UNOFFICIAL-a64_bgN-vndklite-signed.img.gz/download)
- [lineage-19.1-20250606-UNOFFICIAL-a64_bvN](https://sourceforge.net/projects/andyyan-gsi/files/lineage-19.x/lineage-19.1-20250606-UNOFFICIAL-a64_bvN.img.gz/download)
- [lineage-20.0-20251021-UNOFFICIAL-a64_bvN](https://sourceforge.net/projects/andyyan-gsi/files/lineage-20-td/lineage-20.0-20251021-UNOFFICIAL-a64_bvN.img.gz/download)
- [lineage-21.0-20250621-UNOFFICIAL-a64_bvN](https://sourceforge.net/projects/andyyan-gsi/files/lineage-21-td/lineage-21.0-20250621-UNOFFICIAL-a64_bvN.img.gz/download)
- [lineage-21.0-20260324-UNOFFICIAL-a64_bvN](https://sourceforge.net/projects/andyyan-gsi/files/lineage-21-pre-qpr2-td/lineage-21.0-20260412-UNOFFICIAL-a64_bvN.img.gz/download)
- [crDroid-10.13-a64_bvN-Unofficial](https://github.com/naz664/crDroid_gsi/releases/download/v2025.03.08/crDroid-10.13-a64_bvN-Unofficial.img.xz)
- [crDroid-12.0_GSI_treble_arm32_binder64-ab_MICROG-20250802](https://github.com/Doze-off/crdroid_gsi_treble/releases/download/2025-08-02/crDroid-12.0_GSI_treble_arm32_binder64-ab_MICROG-20250802.img.xz)
- [CherishOS-6.0_GSI_treble_arm32_binder64-ab_VANILLA-20250810](https://github.com/Doze-off/CherishOS_gsi/releases/download/2025-08-10/CherishOS-6.0_GSI_treble_arm32_binder64-ab_VANILLA-20250810.img.xz)
- [dotOS-R-v5.2-arm32-binder64-ab-VANILLA-OFFICIAL](dotOS-R-v5.2-arm32-binder64-ab-VANILLA-OFFICIAL)
- [VoltageOS-microg-arm32_binder64-ab-4.5-20250717.114637-UNOFFICIAL](https://github.com/cawilliamson/treble_voltage/releases/download/4.5-20250717.114637/VoltageOS-microg-arm32_binder64-ab-4.5-20250717.114637-UNOFFICIAL.img.xz)
- [system-squeak-arm32_binder64-ab-vndklite-vanilla.img.xz](https://github.com/phhusson/treble_experimentations/releases/download/v416/system-squeak-arm32_binder64-ab-vndklite-vanilla.img.xz)
- [system-squeak-arm32_binder64-ab-gogapps.img.xz](https://github.com/phhusson/treble_experimentations/releases/download/v416/system-squeak-arm32_binder64-ab-gogapps.img.xz)

***

Page created by arimotofu