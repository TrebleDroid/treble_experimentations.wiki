Here's a collection of available GSIs, in order to keep it easy to choose what you want.

- *Only use GSI images with an Android version that's higher or equal to the version of Android that came with your device. Or expert term, Only use GSI images with an Android API level that's higher or equal to the version of VNDK that came with your device (also apply for updated VNDK on certain devices).*
- *If your device uses VNDKLite, only use VNDKLite GSIs. To verify what image is right for your device, check the "Required Image" section of the [Treble Info](https://github.com/TrebleDroid/treble_experimentations/wiki/Frequently-Asked-Questions-(FAQ)#how-can-i-check-if-my-device-is-treble-enabled) app.*
- *All images here **require a System-as-Root ("A/B") partition style**, unless otherwise specified through a column.*

## Official Android 18
|Updated|Image|Maintainer|Links|Sources|Architecture|Security|	
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|17 Dec|Google GSI (Beta)|Google|[Download GMS](https://dl.google.com/developers/android/daifuku/images/gsi/gsi_gms_arm64-exp-DP21.261204.009-17239458-d83220d6.zip) / [Download NO GMS](https://dl.google.com/developers/android/daifuku/images/gsi/aosp_arm64-exp-DP21.261204.009-17239458-b2084319.zip)|Closed|ARM64 - X86|Dec 2026|

## Official Android 17
|Updated|Image|Maintainer|Links|Sources|Architecture|Security|	
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|25 Dec|treble-aosp|cawilliamson|[Telegram](https://t.me/restlessos) / [Download](https://github.com/cawilliamson/treble_aosp/releases)|[GitHub](https://github.com/cawilliamson/treble_aosp)|ARM64|Dec 2026|
|08 Dec|Veliqen OS|Aizner|[Telegram](https://t.me/veliqen) / [Download](https://github.com/eyzner/VELIQEN-OS/releases)|[GitHub](https://github.com/eyzner/VELIQEN-OS)|ARM64|Dec 2026|
|05 Dec|Infinity X|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/ProjectInfinity-X_gsi/releases)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Dec 2026|
|04 Dec|BlueOS|m89wppy|[Download](https://github.com/m89wppy/BlueOS/releases/tag/v1.0-gsi-treble)|[GitHub](https://github.com/m89wppy/BlueOS)|ARM64|Nov 2026|
|01 Dec|MistOS|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/Mist-OS_gsi/releases)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Nov 2026|
|02 Nov|RestlessOS|cawilliamson|[Telegram](https://t.me/restlessos) / [Download](https://github.com/cawilliamson/treble_restlessos/releases/) / [Mirror](https://build.chrisaw.io/)|[GitHub](https://github.com/cawilliamson/treble_restlessos)|ARM64|Oct 2026|
|08 Dec|Google GSI (QPR2)|Google|[Download GMS](https://dl.google.com/developers/android/cinnamonbun/images/gsi/gsi_gms_arm64-exp-CP4A.261205.010-16984108-9f271aa6.zip) / [Download NO GMS](https://dl.google.com/developers/android/cinnamonbun/images/gsi/aosp_arm64-exp-CP4A.261205.010-16984108-d7a143cd.zip) / [Build](https://source.android.com/docs/setup/start/initializing)|[Google](https://android.googlesource.com/platform/manifest)|ARM64 - X86|Sept 2026|
|02 Sept|Google GSI (QPR3 Beta)|Google|[Download GMS](https://googledownloads.cn/developers/android/cinnamonbun/images/gsi/gsi_gms_arm64-exp-DP11.260918.006-16451184-028aa375.zip) / [Download NO GMS](https://googledownloads.cn/developers/android/cinnamonbun/images/gsi/aosp_arm64-exp-DP11.260918.006-16451184-ea6995a5.zip) / [Build](https://source.android.com/docs/setup/start/initializing)|[Google](https://android.googlesource.com/platform/manifest)|ARM64 - X86|Sept 2026|
|17 Sept|Google GSI (QPR1)|Google|[Download GMS](https://googledownloads.cn/developers/android/cinnamonbun/images/gsi/gsi_gms_arm64-exp-CP3A.260905.010-16176746-d55d64aa.zip) / [Download NO GMS](https://googledownloads.cn/developers/android/cinnamonbun/images/gsi/aosp_arm64-exp-CP3A.260905.010-16176746-4a869a69.zip) / [Build](https://source.android.com/docs/setup/start/initializing)|[Google](https://android.googlesource.com/platform/manifest)|ARM64 - X86|Sept 2026|
|16 Jul|Google GSI (QPR2 beta)|Google|[Download GMS](https://dl.google.com/developers/android/cinnamonbun/images/gsi/gsi_gms_arm64-exp-CP41.260701.005-15834971-d6664f6a.zip) / [Download NO GMS](https://dl.google.com/developers/android/cinnamonbun/images/gsi/aosp_arm64-exp-CP41.260701.005-15834971-eaf198c8.zip) / [Build](https://source.android.com/docs/setup/start/initializing)|[Google](https://android.googlesource.com/platform/manifest)|ARM64 - X86|Jul 2026|
|22 Apr|Google GSI (QPR1 beta)|Google|[Download GMS](https://dl.google.com/developers/android/cinnamonbun/images/gsi/gsi_gms_arm64-exp-CP31.260403.005.A1-15246833-3c422ec6.zip) / [Download NO GMS](https://dl.google.com/developers/android/cinnamonbun/images/gsi/aosp_arm64-exp-CP31.260403.005.A1-15246833-96d79047.zip) / [Build](https://source.android.com/docs/setup/start/initializing)|[Google](https://android.googlesource.com/platform/manifest)|ARM64 - X86|Apr 2026|
|26 Feb|Google GSI (Initial Beta)|Google|[Download GMS](https://dl.google.com/developers/android/cinnamonbun/images/gsi/gsi_gms_arm64-exp-CP21.260206.011-14911669-32f205cf.zip) / [Download NO GMS](https://dl.google.com/developers/android/cinnamonbun/images/gsi/aosp_arm64-exp-CP21.260206.011-14911669-04f2dce1.zip) / [Build](https://source.android.com/docs/setup/start/initializing)|[Google](https://android.googlesource.com/platform/manifest)|ARM64 - X86|Feb 2026|


## Unofficial Android 17
|Updated|Image|Maintainer|Links|Sources|Architecture|Security|	
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|21 Dec|LineageOS 24.0|3Rr0rExE404|[Download](https://github.com/3Rr0rExE404/LineageOS_gsi/releases/)|[GitHub](https://github.com/3Rr0rExE404/LineageOS_gsi)|ARM64|Dec 2026|
|07 Dec|RisingOS-Revived|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/Rising-revived_treble/releases)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Nov 2026|
|07 Dec|PixelOS|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/PixelOS_GSI_treble/releases)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Nov 2026|
|04 Dec|DerpFest|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/Derpfest_treble/releases)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Nov 2026|
|02 Dec|crDroid|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/crdroid_gsi_treble/releases)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Nov 2026|
|01 Dec|Evolution X|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/EvoX_treble/releases/)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Nov 2026|
|07 Nov|LineageOS|AndyYan|[Download](https://sourceforge.net/projects/andyyan-gsi/files/lineage-pure-userdebug/lineage-24.0-20261107-UNOFFICIAL-gsi_arm64.img.gz/download)|Closed|ARM64|Oct 2026|
|10 Dec|LineageOS|Aizner|[Download](https://github.com/eyzner/LineageOS-GSI/releases) / [Screenshots](https://github.com/eyzner/LineageOS-GSI#screenshots)|[GitHub](https://github.com/eyzner/LineageOS-GSI)|ARM64|Dec 2026|
|27 Oct|Miku UI|Majokeiko|[Download](https://sourceforge.net/projects/divarelease/files/gsi_phone_arm64_Cinderella_A3/)|[Closed](https://github.com/keiko233/miku-ui-next/)|ARM64|Oct 2026|

## Official Android 16
|Updated|Image|Maintainer|Links|Sources|Architecture|Security|	
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|08 Dec|Lunaris AOSP|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/Lunaris-AOSP_gsi/releases/latest)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Sept 2026|
|28 Oct|MindUI|brcwn|[Download](https://drive.usercontent.google.com/download?id=1QsKNUtCI_y29v1GSdeKXyjCnNZn6V1HK&export=download&authuser=0)|[GitHub](https://github.com/MindOS-Official)|ARM64|Sept 2026|
|24 Oct|BestGSI (End of Life)|Amintum|[Download](https://github.com/amintum/BestGSI/releases/tag/20261024)|[GitHub](https://github.com/amintum/BestGSI)|ARM64|Jun 2026|
|20 Sept|Infinity X (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/ProjectInfinity-X_gsi/releases/latest)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Sept 2026|
|20 Sept|WitAqua (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/WitAqua_treble/releases/tag/2026-01-30)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Sept 2026|
|07 Sept|MistOS (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/Mist-OS_gsi/releases)|[GitHub](https://github.com/Doze-off/patches)|ARM64|May 2026|
|20 Jul|DerpFest (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/Derpfest_treble/releases)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Jul 2026|
|23 Jun|RestlessOS (End of Life)|cawilliamson|[Download](https://github.com/cawilliamson/treble_grapheneos/releases/latest)|[Github](https://github.com/cawilliamson/treble_grapheneos)|ARM64|Jun 2026|
|04 Mar|Miku UI	A2/B3/B4|Miku UI Team|[Download](https://sourceforge.net/projects/divarelease/files/)|Closed|ARM64|Feb 2026|
|14 Jan|QPR3 Google GSI (Beta)|Google|[Download GMS](https://dl.google.com/developers/android/baklava/images/gsi/gsi_gms_arm64-exp-CP11.251209.007.A1-14691868-7d7ce804.zip) / [Download NO GMS](https://dl.google.com/developers/android/baklava/images/gsi/aosp_arm64-exp-CP11.251209.007.A1-14691868-bc2d02c1.zip) / [Build](https://source.android.com/docs/setup/start/initializing)|[Google](https://android.googlesource.com/platform/manifest)|ARM64 - X86|Jan 2026|
|02 Dec|QPR2 Google GSI|Google|[Download GMS](https://dl.google.com/developers/android/baklava/images/gsi/gsi_gms_arm64-exp-BP4A.251205.006-14401865-f8760221.zip) / [Download NO GMS](https://dl.google.com/developers/android/baklava/images/gsi/aosp_arm64-exp-BP4A.251205.006-14401865-2171cf0e.zip) / [Build](https://source.android.com/docs/setup/start/initializing)|[Google](https://android.googlesource.com/platform/manifest)|ARM64 - X86|Dec 2025|
|23 Nov|BreezeUI|Cotton Cloud Mods|[Telegram](https://t.me/CottonCloudMods) / [Download](https://t.me/CottonCloudFiles/355/1919)|Closed|ARM64|? 2025|
|04 Nov|MurasakiOS|AndroDumb|[Telegram](https://t.me/androdumbstuff) / [Download](https://t.me/GSILabFiles/36)|Closed|ARM64|Oct 2025|
|03 Sept|QPR1 Google GSI|Google|[Download GMS](https://dl.google.com/developers/android/baklava/images/gsi/gsi_gms_arm64-exp-BP3A.250905.014-13873947-346aad89.zip) / [Download NO GMS](https://dl.google.com/developers/android/baklava/images/gsi/aosp_arm64-exp-BP3A.250905.014-13873947-f9b599ff.zip) / [Build](https://source.android.com/docs/setup/start/initializing)|[Google](https://android.googlesource.com/platform/manifest)|ARM64 - X86|Septt 2025|
|17 Jun|AOSP|TrebleDroid Builders|[Download](https://github.com/TrebleDroid/treble_experimentations/releases/tag/ci-20250617)|[GitHub](https://github.com/TrebleDroid)|ARM64 - Binder|Jun 2025|
|03 Jun|Google GSI (Initial)|Google|[Download GMS](https://dl.google.com/developers/android/baklava/images/gsi/gsi_gms_arm64-exp-BP2A.250605.031.A3-13578795-38e52cb0.zip) / [Download NO GMS](https://dl.google.com/developers/android/baklava/images/gsi/aosp_arm64-exp-BP2A.250605.031.A3-13578795-82277143.zip) / [Build](https://source.android.com/docs/setup/start/initializing)|[Google](https://android.googlesource.com/platform/manifest)|ARM64 - X86|Jun 2025|

## Unofficial Android 16
|Updated|Image|Maintainer|Links|Sources|Architecture|Security|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|19 Dec|Lineage23.2-MicroG|Colors|[Download](https://sourceforge.net/projects/lineageos-4-microg/files/GSI/16/)|Closed|a64/ARM64|Dec 2026|
|09 Dec|BaiKalOS|anna-adnana|[Download](https://sourceforge.net/projects/crdroidos/files/GSI/)|Closed|ARM64|Dec 2026|
|25 Nov|eOS4.6|Colors|[Download](https://sourceforge.net/projects/e-os/files/GSI/16/)|Closed|ARM64|Nov 2026|
|17 Oct|AxionOS (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/axion_aosp/releases/tag/2026-10-17)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Sept 2026|
|09 Oct|Lineage23.2-SU|Colors|[Download](https://sourceforge.net/projects/lineageos-4-microg/files/GSI/16/)|Closed|ARM64|Oct 2026|
|07 Oct|Project Shinkai (test build)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://gofile.io/d/gfHs1YZx)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Aug 2026|
|30 Sept|AxionOS 2.8|itisFarzin|[Telegram](https://t.me/itisFarzinBuilds) / [Download](https://github.com/itisFarzin/AxionOS_GSI/releases/tag/AxionOS-2.8-20260930)|[GitHub](https://github.com/itisFarzin/AxionOS_GSI)|ARM64|Sept 2026|
|22 Sept|crDroid (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/crdroid_gsi_treble/releases/tag/2026-09-22)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Sept 2026|
|20 Sept|Evolution X (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/EvoX_treble/releases/tag/2026-09-20)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Sept 2026|
|15 Sept|Lineage23.2|ohotnik.88|[Download](https://mega.nz/folder/aGQ0BB7S#rYetdegc5CCV6r_fUzYL9g)|Closed|a64/ARM64|Aug 2026|
|14 Sept|BaiKalOS V16.2|ohotnik.88|[Download](https://mega.nz/folder/h7kSwQ7J#ZkRMpPY_J8DubuTedN-w1A)|Closed|a64/ARM64|Jun 2026|
|8 Sept|PresenceOS-Pilot|Paul|[Download](https://mega.nz/file/OQ00DDgY#cM7G__zifGbSg8Vqo9UwlnFYg2LA9ZuqajL2-LbA3Ck)|Closed|ARM64|Jun 2026|
|16 Aug|Project CiRCLE (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/Project-CiRCLE_gsi/releases/latest)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Jul 2026|
|16 Aug|AyakaUI (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/AyakaUI_GSI/releases/latest)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Jul 2026|
|12 Aug|Project Sakura (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/ProjectSakura_gsi/releases)|[GitHub](https://github.com/Doze-off/patches)|ARM64|May 2026|
|13 Jul|AxionOS 2.7|itisFarzin|[Telegram](https://t.me/itisFarzinBuilds) / [Download](https://github.com/itisFarzin/AxionOS_GSI/releases/tag/AxionOS-2.7-20260711)|[GitHub](https://github.com/itisFarzin/AxionOS_GSI)|ARM64|Jul 2026|
|11 Jul|VoltageOS (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/voltage_a16_treble/releases)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Jul 2026|
|10 Jul|Matrixx (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/Matrixx_treble/releases#release-2026-07-10)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Jul 2026|
|10 Jul|AlphaDroid|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/Alphadroid_gsi/releases)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Jul 2026|
|09 Jul|RisingOS-Revived (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/Rising-revived_treble/releases/tag/2026-07-09)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Jul 2026|
|23 Jun|crDroid (MisterZtr based)|Lost-Entrepreneur439|[Download](https://github.com/Lost-Entrepreneur439/crDroid-gsi-MisterZtr-based/releases/latest)|[GitHub](https://github.com/Lost-Entrepreneur439/crDroid-gsi-MisterZtr-based)|ARM64 - Binder|Jun 2026|
|20 Jun|Lineage23.2 (MisterZtr based)|Lost-Entrepreneur439|[Download](https://github.com/Lost-Entrepreneur439/LineageOS-a64_gsi/releases/tag/2026-06-20)|[GitHub](https://github.com/Lost-Entrepreneur439/LineageOS-a64_gsi)|arm32/binder64|Jun 2026|
|03 Jun|LineageOS (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/lineage_treble/releases/tag/2026-06-03)|[GitHub](https://github.com/Doze-off/patches)|ARM64|May 2026|
|29 May|GenesisOS (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/Genesis_treble/releases/tag/2026-05-29)|[GitHub](https://github.com/Doze-off/patches)|ARM64|May 2026|
|24 May|LineageOS 23.2|MisterZtr|[Download](https://github.com/MisterZtr/LineageOS_gsi/releases/tag/v2026.05.24-lineage23.2)|[GitHub](https://github.com/MisterZtr/LineageOS_gsi)|ARM64|May 2026|
|11 Jun|Clover (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/Clover_treble/releases/tag/2026-06-11)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Jun 2026|
|17 May|YAAP (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/YAAP_treble/releases/tag/2026-05-17)|[GitHub](https://github.com/Doze-off/patches)|ARM64|May 2026|
|02 May|PixelOS (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/PixelOS_GSI_treble/releases#release-2026-06-28)|[GitHub](https://github.com/Doze-off/patches)|ARM64|May 2026|
|02 May|AviumUI (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/AviumUI_gsi/releases)|[GitHub](https://github.com/Doze-off/patches)|ARM64|May 2026|
|05 Mar|LumineDroid (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/luminedroid_gsi/releases)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Mar 2026|
|12 Jan|EuclidOS (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/EuclidOS_gsi/releases/tag/2026-01-11)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Sept 2025|
|19 Dec|VoltageOS|itisFarzin|[Telegram](https://t.me/itisFarzinBuilds) / [Download](https://github.com/itisFarzin/VoltageOS_GSI/releases/tag/voltageos-5.3-20251219)|[GitHub](https://github.com/itisFarzin/VoltageOS_GSI)|ARM64|Nov 2025|
|07 May|Clover|ChonDoit|[Telegram](https://t.me/elranchodecornelio) / [Download](https://github.com/ChonDoit/treble_clover_patches/releases/tag/v20260507)|[GitHub](https://github.com/ChonDoit/treble_clover_patches)|ARM64|Apr 2025|
|23 Nov|SunDroid|Dtyaa|[Download](https://drive.google.com/file/d/1TyDXFXWlwP2zCDGKglQK8zWYy75YugSy/view?usp=sharing)|Closed|ARM64 (EROFS Only)|? 2025|
|10 Nov|Evolution X|*Anonymous*|[Download](https://t.me/GSILabFiles/57)|Closed|ARM64|? 2025|
|31 May|SuperiorOS|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/SuperiorOS_treble/releases/latest)|[GitHub](https://github.com/Doze-off/patches)|ARM64|May 2026|
|27 Oct|LineageOS|MisterZtr|[Download](https://github.com/MisterZtr/LineageOS_gsi/releases/tag/v2025.10.27-lineage23.0)|[GitHub](https://github.com/MisterZtr/LineageOS_gsi)|ARM64|Oct 2025|
|06 Sept|LeanOS (End of Life)|chrisaw|[Download](https://github.com/LeOS-LeanOS/treble_leanos/releases/tag/16.0.0_r2-202509052330) / [Mirror](https://build.chrisaw.io/)|[GitHub](https://github.com/LeOS-LeanOS/treble_leanos)|ARM64 - Binder|Septt 2025|
|10 Aug|CherishOS (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/CherishOS_gsi/releases/latest)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Aug 2025|
|06 Aug|PixelOS|mytja|[Download](https://github.com/mytja/treble_pixelos/releases/tag/20250806)|[Github](https://github.com/mytja/treble_pixelos)|ARM64|Aug 2025|
|26 Jun|AOSP|ponces|[Telegram](https://t.me/phhtreble) / [Download](https://github.com/ponces/treble_aosp/releases/tag/v2025.06.25)|[GitHub](https://github.com/ponces/treble_aosp)|ARM64|Jun 2025|
|21 Jun|LessAOSP|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/lessAOSP_treble/releases/latest)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Jun 2025|

## Official Android 15
|Updated|Image|Maintainer|Links|Sources|Architecture|Security|		
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|02 Nov|AstralOS|bearbeing|[Telegram](https://t.me/+lRYgKvE7l-hiZGE0) / [Download](https://drive.usercontent.google.com/download?id=1theKS_LCAfdCmIhu6_GvQiXRUMc_4KhF&export=download&authuser=0)|[GitHub](https://github.com/olaffx)|ARM64|Oct 2026|
|07 Dec|MurasakiOS (End of Life)|AndroDumb|[Telegram](https://t.me/bendygsichat/1422)|Closed|ARM64|Jun 2025|
|15 Jul|DerpFest (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/Derpfest_treble/releases/tag/2025-07-15)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Jul 2025|
|12 Jul|Infinity X (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/manifest/releases/tag/2025-07-12)|[GitHub](https://github.com/Doze-off/manifest)|ARM64|Jul 2025|
|08 Jun|WitAqua (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/WitAqua_treble/releases/tag/2025-06-08)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Jun 2025|
|15 Apr|AOSP|TrebleDroid Builders|[Download](https://github.com/TrebleDroid/treble_experimentations/releases)|[GitHub](https://github.com/TrebleDroid)|ARM64 - Binder|Apr 2025|
|14 Apr|QPR2 Google GSI|Google|[Download GMS](https://dl.google.com/developers/android/vic/images/gsi/gsi_gms_arm64-exp-BP1A.250405.005.C1-13151952-48d6db2a.zip) / [Download NO GMS](https://dl.google.com/developers/android/vic/images/gsi/aosp_arm64-exp-BP1A.250405.005.C1-13151952-61d23231.zip) / [Build](https://source.android.com/docs/setup/start/initializing)|[Google](https://android.googlesource.com/platform/manifest)|ARM64 - X86|Apr 2025|
|15 Oct|Initial release Google GSI|Google|[Download GMS](https://dl.google.com/developers/android/vic/images/gsi/gsi_gms_arm64-exp-AP3A.241005.015-12366759-0fdc93fe.zip) / [Download NO GMS](https://dl.google.com/developers/android/vic/images/gsi/aosp_arm64-exp-AP3A.241005.015-12366759-3c0ee79d.zip) / [Build](https://source.android.com/docs/setup/start/initializing)|[Google](https://android.googlesource.com/platform/manifest)|ARM64 - X86|Oct 2024|

## Unofficial Android 15
|Updated|Image|Maintainer|Links|Sources|Architecture|Security|		
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|25 Nov|eOS4.6|Colors|[Download](https://sourceforge.net/projects/e-os/files/GSI/15/) / [e Forum](https://community.e.foundation/t/unofficial-gsi-android-15/71674)|Closed|ARM64|Nov 2026|
|05 Aug|crDroid 11.17|anna-adnana|[Download](https://sourceforge.net/projects/crdroidos/files/GSI/)|Closed|ARM64|Aug 2026|
|05 Jan|LineageOS|MisterZtr|[Download](https://github.com/MisterZtr/LineageOS_gsi/releases/tag/v2026.01.05-lineage22.2)|[GitHub](https://github.com/MisterZtr/LineageOS_gsi)|ARM64|Dec 2025|
|17 Jul|VoltageOS (End of Life)|chrisaw|[Download](https://github.com/cawilliamson/treble_voltage/releases/tag/4.5-20250717.114637)|[GitHub](https://github.com/cawilliamson/treble_voltage)|ARM64 - Binder|Jun 2025|
|22 Jun|Komodo (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/Komodo_treble/releases/tag/2025-06-22)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Apr 2025|
|06 Mar|GrapheneOS (End of Life)|Nullvalue|[XDA](https://xdaforums.com/t/gsi-android15-grapheneos-unofficial-prototype.4723181) / [Download](https://mega.nz/file/qWAXlQDZ#sqNQ0BGNfOTIiDbNVXyXt58y-L8BwSmPStPsBfGcg64)|[XDA-MEGA (In Parts)](https://xdaforums.com/t/gsi-android15-grapheneos-unofficial-prototype.4723181/)|ARM64|Feb 2025|
|22 Jun|Matrixx (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/Matrixx_treble/releases/tag/2025-06-22)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Jun 2025|
|22 Jun|LineageOS "Light"|AndyYan|[XDA](https://xdaforums.com/t/gsi-15-lineageos-22-light-poc.4711135/) / [Download](https://sourceforge.net/projects/andyyan-gsi/files/lineage-22-light/)|[GitHub](https://github.com/AndyCGYan/lineage_build_unified/tree/lineage-22-light)|ARM64|Jun 2025|
|21 Jun|AxionOS (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/axion_aosp/releases/tag/2025-06-21)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Jun 2025|
|20 Jun|GenesisOS (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/Genesis_treble/releases/tag/2025-06-20)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Jun 2025|
|18 Jun|crDroid (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/android_crdroid/releases/tag/2025-06-18)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Jun 2025|
|13 Jun|LineageOS "TD" (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/lineage_treble/releases/tag/2025-06-13)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Jun 2025|
|10 Jun|SuperiorOS (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/SuperiorOS_treble/releases/tag/2025-06-10)|[GitHub](https://github.com/Doze-off/patches## )|ARM64|Jun 2025|
|09 Jun|Evolution X (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/EvoX_treble/releases/tag/2025-06-09)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Jun 2025|
|08 Jun|AICP (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/AICP_treble/releases)|[GitHub](https://github.com/Doze-off/patches)|ARM64|May 2025|
|08 Jun|Halcyon (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/halcyon_treble/releases)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Apr 2025|
|07 Jun|HorizonDroid (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/HorizonDroid_treble/releases/tag/2025-06-07)|[GitHub](https://github.com/HorizonV2)|ARM64|Jun 2025|
|07 Jun|Project Pixelage (End of Life)|Doze-off|[Download](https://github.com/Doze-off/android_manifest_pixelage/releases/tag/2025-06-07)|[GitHub](https://github.com/Doze-off/android_manifest_pixelage)|ARM64|May 2025|
|17 May|PixelOS|mytja|[Download](https://github.com/mytja/treble_pixelos/releases/tag/20250517)|[Github](https://github.com/mytja/treble_pixelos)|ARM64|May 2025|
|13 May|AOSP|ponces|[Telegram](https://t.me/phhtreble) / [Download](https://github.com/ponces/treble_aosp/releases)|[GitHub](https://github.com/ponces/treble_aosp)|ARM64|May 2025|
|05 May|Orion (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/orion_treble/releases/tag/2025-05-05)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Apr 2025|
|04 May|BlissOS (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/blissOS_treble/releases)|[GitHub](https://github.com/Doze-off/patches)|ARM64|Apr 2025|
|29 Apr|BlackIron (End of Life)|Doze-off|[Telegram](https://t.me/dozeoff_treble) / [Download](https://github.com/Doze-off/manifest_black/releases)|[GitHub](https://github.com/Doze-off/manifest_black)|ARM64|Apr 2025|
|21 Apr|Evolution X (End of Life)|mytja|[Download](https://github.com/mytja/treble_evo/releases/tag/20250421) / [Mirror 1](https://git.severkar.eu/mytja/treble_evo/releases/tag/20250421)|[GitHub](https://github.com/mytja/treble_evo)|ARM64|Apr 2025|
|21 Mar|Miku UI|yukineko2233|[Download](https://github.com/yukineko2233/treble_build_miku/releases)|[GitHub](https://github.com/yukineko2233/treble_build_miku)|ARM64|Mar 2025|
|17 Nov|KLC OS|Kanagawa Yamada|[Telegram](https://t.me/KanagawaLabCom) / [Download](https://github.com/LoggingNewMemory/KLC_OS/releases)|[GitHub](https://github.com/LoggingNewMemory/KLC_OS/)|ARM64|Nov 2024|


## Latest Android 12, 13, 14 GSIs
|Updated|Version|Image|Maintainer|Links|Sources|Architecture|Security|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|24 Nov|14|eOS4.6|Colors|[Download](https://sourceforge.net/projects/e-os/files/GSI/)|Closed|ARM64|Nov 2026|
|20 Jul|14|iodéOS|iodé.tech|[Download release](https://gitlab.iode.tech/ota/release/-/tree/master/gsi) / [Download beta](https://gitlab.iode.tech/ota/betas)|[GitLab](https://gitlab.iode.tech/os/public/manifests/android)|ARM64|Sept 2025|
|04 Jan|14|PhantomAOSP |imphantomxd| [Download](https://github.com/imphantomxd/PhantomAOSP/releases/tag/v2026.01.04)|Closed|ARM64|?|
|28 Dec|13|Pixel Experience Plus|ChonDoit|[Telegram](https://t.me/elranchodecornelio) / [Download](https://github.com/ChonDoit/treble_peplus_patches/releases/latest)|[GitHub](https://github.com/ChonDoit/treble_peplus_patches)|ARM64|Dec 2025|
|08 Dec|14|OxygenAOSP |imphantomxd| [Download](https://github.com/imphantomxd/treble_aosp/releases/tag/v2025.12.08)|[Github](https://github.com/imphantomxd/treble_aosp)|ARM64|?|
|02 Dec|14|MurasakiOS [EOL]|AndroDumb|[Telegram](https://t.me/androdumbstuff) / [Download](https://t.me/bendygsichat/1285?single)|Closed|ARM64|?|
|29 Nov|13|MurasakiOS [EOL]|AndroDumb|[Telegram](https://t.me/androdumbstuff) / [Download](https://t.me/bendygsichat/1131?single)|Closed|ARM64|?|
|19 Aug|14|LineageOS Light|AndyYan|[Download](https://sourceforge.net/projects/andyyan-gsi/files/lineage-21-pre-qpr2-light/)|[Github](https://github.com/AndyCGYan/lineage_build_unified)|ARM64 - Binder|Aug 2025|
|18 Aug|14|LineageOS TD-based|AndyYan|[XDA](https://xdaforums.com/t/gsi-14-lineageos-21-trebledroid-based.4654132/) / [Download](https://sourceforge.net/projects/andyyan-gsi/files/lineage-21-pre-qpr2-td/)|[Github](https://github.com/AndyCGYan/lineage_build_unified/tree/lineage-21-td)|ARM64 - Binder|Aug 2025|
|06 Jun|13|LineageOS<br>TD-based|AndyYan|[XDA](https://forum.xda-developers.com/t/gsi-13-lineageos-20-trebledroid-based.4517345/) / [Download](https://sourceforge.net/projects/andyyan-gsi/files/lineage-20-td/)|[GitHub](https://github.com/AndyCGYan/lineage_build_unified/tree/lineage-20-td)|ARM64 - Binder|Feb 2025|
|06 Jun|12|LineageOS 19.1|AndyYan|[Download](https://sourceforge.net/projects/andyyan-gsi/files/lineage-19.x/)|[GitHub](https://github.com/AndyCGYan/lineage_build_unified/tree/lineage-19.1)|ARM64 - Binder|Jan 2025|
|05 Aug|14|AOSP|Google|[Download](https://ci.android.com/builds/branches/aosp-android14-gsi/grid?) / [Build](https://source.android.com/docs/setup/start/initializing)|[Google](https://android.googlesource.com/platform/manifest)|ARM64 - X86|Jun 2024|
|20 Aug|13|AOSP|Google|[Download](https://ci.android.com/builds/branches/aosp-android13-gsi/grid?) / [Build](https://source.android.com/docs/setup/start/initializing)|[Google](https://android.googlesource.com/platform/manifest)|ARM64 - X86|May 2024|
|09 Aug|12|AOSP|Google|[Downloads](https://ci.android.com/builds/branches/aosp-android12-gsi/grid?)|[Android](https://android.googlesource.com/platform/manifest) / [Build](https://source.android.com/docs/setup/start/initializing)|ARM64 - X86|May 2024|





<br>
<details>
<summary><i><b>Legacy GSIs (Discontinued)</b></i></summary>
<br>

## Official Android 14		
|Updated|Image|Maintainer|Links|Sources|Architecture|Security|		
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|08 May 2024|AOSP|TrebleDroid Builders|[Download](https://github.com/TrebleDroid/treble_experimentations/releases/tag/ci-20240508)|[GitHub](https://github.com/TrebleDroid)|ARM64 - Binder|Mar 2024|
|25 Sept|RisingOS (End of Life)|UniversalX|[Telegram](https://t.me/universalgsi) /[Download](https://sourceforge.net/projects/risingos-official/files/5.x/) |[GitHub](https://github.com/RisingOSS-devices/android_device_phh_treble)|ARM64|Sept 2024|
|09 Sept|EverestOS (End of Life)|kaii-lb|[Telegram](https://t.me/kaiis_stuff/) / [Download](https://github.com/kaii-lb/treble_manifest/releases/tag/v1.3)|[GitHub](https://github.com/kaii-lb/treble_everest)|ARM64|Sept 2024|
|15 Apr|Project Elixir|UniversalX|[XDA](https://xdaforums.com/t/gsi-14-0-gsi-project-elixir-official-stable-aosp.4650522/) / [Download](https://projectelixiros.com/device/gsi) / [Telegram](https://t.me/universalgsi)|[GitHub](https://github.com/projectelixir-devices/device_phh_treble/)|ARM64|Apr 2024|

## Unofficial Android 14	
|Updated|Image|Maintainer|Links|Sources|Architecture|Security|		
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|24 Nov|LineageOS "Light" (Discontinued)|AndyYan|[XDA](https://xdaforums.com/t/gsi-14-lineageos-21-light.4653433/) / [Download](https://sourceforge.net/projects/andyyan-gsi/files/lineage-21-pre-qpr2-light/)|[Github](https://sourceforge.net/projects/andyyan-gsi/files/lineage-21-pre-qpr2-light/)|ARM64|Nov 2025|
|22 Apr 2025|Evolution X (End of Life)|mytja|[Download](https://github.com/mytja/treble_evo/releases/tag/20250422) / [Mirror 1](https://git.severkar.eu/mytja/treble_evo/releases)|[GitHub](https://git.severkar.eu/mytja/treble_evo/releases/tag/20250422)|ARM64|Apr 2025|
|15 Mar 2025|SuperiorOS (End Of Life)|ChonDoit|[Telegram](https://t.me/elranchodecornelio/271) / [Download](https://github.com/ChonDoit/treble_superior_patches/releases/tag/A14)|[Github](https://github.com/ChonDoit/treble_superior_patches)|ARM64|Dec 2024|
|08 Mar 2025|crDroid|Nazim|[Telegram](https://t.me/naz_dev) / [Download](https://github.com/naz664/crDroid_gsi/releases)| [GitHub](https://github.com/naz664/crDroid_gsi)|ARM64 - Binder|Feb 2025|
|11 Jan 2025|Project Matrixx|ChonDoit|[Telegram](https://t.me/elranchodecornelio/279) / [Download](https://github.com/ChonDoit/treble_matrixx_patches/releases/tag/A14)|[Github](https://github.com/ChonDoit/treble_matrixx_patches)|ARM64|Dec 2024|
|21 May|Evolution XYZ|ngankbka|[Download](https://github.com/ngankbka/treble_evolution/releases/)|[GitHub](https://github.com/ngankbka/treble_evolution)|ARM64|May 2024|
|07 Feb|Evolution X|Ahnet|[Telegram](https://t.me/ahnetgsi) / [Download](https://github.com/ahnet-69/treble_evo/releases)|[GitHub](https://github.com/ahnet-69/treble_evo)|ARM64|Feb 2024|
|15 Sept|VoltageOS (End of Life) |chrisaw|[Telegram](https://t.me/ahnetgsi) / [Download](https://github.com/cawilliamson/treble_voltage/releases/)|[GitHub](https://github.com/cawilliamson/treble_voltage)|ARM64 - Binder|Sept 2024|
|24 Aug|PixelOS (Archived)|MisterZtr|[Download](https://github.com/MisterZtr/PixelOS_gsi/releases)|[GitHub](https://github.com/MisterZtr/PixelOS_gsi)|ARM64|Aug 2024|
|18 Aug|ImbrogliOS (End of Life) |imbroglius|[XDA](https://xdaforums.com/t/gsi-14-imbroglios-v2024-08-09-aosp-android-14-0-0_r61-pure-full-edition.4681055//) / [Download](https://github.com/imbroglius/imbroglios_gsi/releases/tag/v2024.08.18//)|[Github](https://github.com/imbroglius/imbroglios_gsi)|ARM64|Aug 2024|
|16 Aug|AOSP (End of Life)|ponces|[Telegram](https://t.me/phhtreble) / [Download](https://github.com/ponces/treble_aosp/releases)|[GitHub](https://github.com/ponces/treble_aosp)|ARM64|Aug 2024|
|10 Aug|Miku UI (End of Life)|xiaoleGun|[Download](https://github.com/xiaoleGun/treble_build_miku/releases)|[GitHub](https://github.com/xiaoleGun/treble_build_miku)|ARM64 - Binder|Aug 2024|
|18 Jul|Project Sakura (Archived)|ChonDoit|[Telegram](https://t.me/elranchodecornelio/252) / [Download](https://github.com/ChonDoit/treble_sakura_patches/releases)|[Github](https://github.com/ChonDoit/treble_sakura_patches)|ARM64|Jul 2024|
|12 Mar|CherishOS (Archived)|YukiMetaa|[Download](https://github.com/YukiMetaa/treble_cherish/releases/)|[GitHub](https://github.com/YukiMetaa/treble_cherish)|ARM64|Feb 2024|
|17 Mar|ApolloOS (Archived)|YukiMetaa|[Download](https://github.com/YukiMetaa/treble_apollo/releases/)|[GitHub](https://github.com/YukiMetaa/treble_apollo)|ARM64|Feb 2024|
|10 Mar|HorizonDroid|Braia|[Telegram](https://t.me/TrebleUniverseChat) / [Download](https://sourceforge.net/projects/braiagsi/files/HorizonDroid/)|-|ARM64|Feb 2024|
|24 Feb|LeOS-U (Archived)|Harvey186|[DL1](https://drive.proton.me/urls/JF352AYSS4#YkXliW8T03Cp) / [DL2](https://leos-cloud.de/s/JFrFgLgSSTEMtmL) / [Telegram](https://t.me/LeOS_Support)|-|ARM64 - Binder|Feb 2024|
|12 Feb|DerpFest|KoysX|[Download](https://github.com/KoysX/treble_DerpFest_GSI/releases)|[GitHub](https://github.com/KoysX/treble_DerpFest_GSI) |ARM64|Feb 2024|
|Dec 2023|CRdroid|Braia|[Telegram](https://t.me/DroidZoneBR) / [Download](https://sourceforge.net/projects/braiagsi/files/Test/)|[GitHub](https://github.com/Antony-Braiano)|ARM64|Dec 2023|
|Dec 2023|Evolution X|KoysX|[Download](https://github.com/KoysX/treble_build_evo/releases)|[GitHub](https://github.com/KoysX/treble_build_evo) |ARM64|Nov 2023|
|Oct 2023|Evolution X (Archived)|boydaihungst|[Download](https://github.com/boydaihungst/treble_build_evo/releases)| [GitHub](https://github.com/boydaihungst/treble_build_evo/)|ARM64|Oct 2023|

## Official Android 13		
|Updated|Image|Maintainer|Links|Sources|Architecture|Security|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|13 Jan|LeOS 20 (Out of Maintenance) |Harvey186|[DL1](https://drive.proton.me/urls/JF352AYSS4#YkXliW8T03Cp) / [DL2](https://leos-cloud.de/s/JFrFgLgSSTEMtmL) / [Telegram](https://t.me/LeOS_Support)|-|ARM64 - Binder|Jan 2024|
|Nov 2023|Project Elixir|KrutosX & Lynix|[XDA](https://forum.xda-developers.com/t/gsi-rom-project-elixir-3-5-android-13-0-aosp-official-13-01-2023.4541063/) / [Download](https://www.pling.com/p/1960767/) / [Telegram](https://t.me/universalgsi)|[GitHub](https://github.com/projectelixir-devices/device_phhgsi_generic/)|ARM64|Oct 2023|
|Sept 2023|AOSP|TrebleDroid Builders|[Download](https://github.com/TrebleDroid/treble_experimentations/releases)|[GitHub](https://github.com/TrebleDroid)|ARM64 - Binder|Aug 2023|
|Jul 2023|LeafOS BETA|Linux4|[DL](https://dl.leafos.org/beta/leaf_gsi_arm64/) / [Telegram](https://t.me/leafos)|[GitHub](https://github.com/LeafOS-Project/)|ARM64|Jul 2023|

## Unofficial Android 13		
|Updated|Image|Maintainer|Links|Sources|Architecture|Security|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|20 Aug|SuperiorOS|ChonDoit|[Telegram](https://t.me/elranchodecornelio/250) / [Download](https://github.com/ChonDoit/treble_superior_patches/releases/tag/A13)|[Github](https://github.com/ChonDoit/treble_superior_patches)|ARM64|A/B|Aug 2024|
|21 Jul|DerpFest|MarisaDAZA|[Download](https://github.com/MarisaDAZA/treble_DerpFest_GSI/releases)|[GitHub](https://github.com/MarisaDAZA/treble_DerpFest_GSI)|ARM64|A/B|Jul 2024|
|01 Jul|crDroid|ChonDoit|[Telegram](https://t.me/elranchodecornelio/250) / [Download](https://github.com/ChonDoit/treble_crdroid_patches/releases/tag/A13-Signed)|[GitHub](https://github.com/ChonDoit/treble_crdroid_patches)|ARM64|A/B|May 2024|
|14 Mar|AfterLifeOS (Out of Maintenance)|ChonDoit|[Telegram](https://t.me/elranchodecornelio/192) / [Download](https://github.com/ChonDoit/treble_afterlife_patches/releases)|[Github](https://github.com/ChonDoit/treble_afterlife_patches)|ARM64|A/B|Feb 2024|
|24 Jan|ColtOS|ChonDoit|[Telegram](https://t.me/elranchodecornelio/192) / [Download](https://github.com/ChonDoit/treble_colt_patches/releases)|[Github](https://github.com/ChonDoit/treble_colt_patches)|ARM64|A/B|Jan 2024|
|15 Feb|LineageOS<br>"Light"|AndyYan|[XDA](https://forum.xda-developers.com/t/gsi-13-lineageos-20-light.4509315/) / [Download](https://sourceforge.net/projects/andyyan-gsi/files/lineage-20-light/)|[GitHub](https://github.com/AndyCGYan/lineage_build_unified/tree/lineage-20-light)|ARM64|Feb 2024|
|Nov 2023|Miku UI|xiaoleGun|[Download](https://github.com/xiaoleGun/treble_build_miku/releases)|[GitHub](https://github.com/xiaoleGun/treble_build_miku)|ARM64 - Binder|Nov 2023|
|Nov 2023|BaikalOS|ChonDoit|[Telegram](https://t.me/elranchodecornelio/192) / [Download](https://github.com/ChonDoit/treble_baikal_patches/releases)|[Github](https://github.com/ChonDoit/treble_baikal_patches)|ARM64|Oct 2023| 
|Nov 2023|Superior OS|ChonDoe|[Telegram](https://t.me/elranchodecornelio/192) / [Download](https://github.com/ChonDoit/treble_superior_patches/releases)|[GitHub](https://github.com/ChonDoit/treble_superior_patches)|ARM64|Oct 2023|
|Oct 2023|ArrowOS|Nazim|[Telegram](https://t.me/naz_dev) / [Download](https://github.com/naz664/ArrowOS_gsi/releases)| [GitHub](https://github.com/naz664/)|ARM64 - Binder|Sept 2023|
|Oct 2023|Cherish OS|ChonDoe|[Telegram](https://t.me/elranchodecornelio) / [Download](https://github.com/ChonDoit/treble_cherishos_patches/releases)|[GitHub](https://github.com/ChonDoit/treble_cherishos_patches)|ARM64|Sept 2023|
|Oct 2023|crDroid|Nazim|[Telegram](https://t.me/naz_dev) / [Download](https://github.com/naz664/crDroid_gsi/releases)| [GitHub](https://github.com/naz664/)|ARM64 - Binder|Oct 2023|
|Oct 2023|SparkOS|Nazim|[Telegram](https://t.me/naz_dev) / [Download](https://github.com/naz664/SparkOS_gsi/releases/tag/v2023.10.15)| [GitHub](https://github.com/naz664/)|ARM64 - Binder|Sept 2023|
|Oct 2023|AlphaDroid|ChonDoe|[Telegram](https://t.me/elranchodecornelio) / [Download](https://github.com/ChonDoit/treble_alphadroid_patches/releases/tag/A13-v20231009)|[GitHub](https://github.com/ChonDoit/treble_alphadroid_patches)|ARM64|Oct 2023|
|Oct 2023|DerpFest|KoysX| [Download](https://github.com/KoysX/treble_DerpFest_GSI/releases)|[GitHub](https://github.com/KoysX/treble_DerpFest_GSI)|ARM64|Oct 2023|
|Oct 2023|RisingOS|MisterZtr|[Download](https://github.com/MisterZtr/RisingOS_gsi/releases)|[GitHub](https://github.com/MisterZtr/RisingOS_gsi)|ARM64|Sept 2023|
|Sept 2023|VoltageOS|Ahnet|[Telegram](https://t.me/ahnetgsi) / [Download](https://github.com/ahnet-69/treble_voltage/releases)|[GitHub](https://github.com/ahnet-69/treble_voltage)|ARM64|Sept 2023|
|Sept 2023|Evolution X|ponces|[Telegram](https://t.me/poncesgsi) / [Download](https://github.com/ponces/treble_build_evo/releases/tag/v2023.09.14)|[GitHub](https://github.com/ponces/treble_build_evo)|ARM64|Aug 2023|
|Sept 2023|Pixel Experience (Plus)|ponces|[XDA](https://forum.xda-developers.com/t/gsi-unofficial-12-pixel-experience.4354695/) / [Download](https://github.com/ponces/treble_build_pe/releases/) / [Telegram](https://t.me/poncesgsi)|[GitHub](https://github.com/ponces/treble_build_pe/tree/thirteen)|ARM64|Aug 2023|
|Sept 2023|YAAP|Ahnet|[Telegram](https://t.me/ahnetgsi) / [Download](https://github.com/ahnet-69/treble_yaap/releases)|[GitHub](https://github.com/ahnet-69/treble_yaap)|ARM64|Aug 2023|
|Aug 2023|ProjectBlaze|j7b3y|[Download](https://sourceforge.net/projects/any-artifact/files/GSI/ProjectBlaze/v2.5_230224/)|[GitHub](https://github.com/j7b3y/treble_pb)|ARM64|Aug 2023|
|Aug 2023|PixelOS|MisterZtr|[Download](https://github.com/MisterZtr/PixelOS_gsi/releases/tag/v2023.08.21)|[GitHub](https://github.com/MisterZtr/PixelOS_gsi)|ARM64|Aug 2023|
|Jul 2023|LeaOS (LOS20)|Iceows|[Telegram](https://t.me/leaos_group) / [Download](https://sourceforge.net/projects/altairfr-huawei/files/LeaOS-20.0/)|[GitHub](https://github.com/Iceows/lineage_build_leaos)|ARM64|Jul 2023|
|Jul 2023|Firmware Collection|TheAtt1la|[Download](https://sourceforge.net/projects/thegsis/files/) / [Telegram](https://t.me/the_gsis)|[GitHub](https://github.com/TheAtt1la/)|ARM64 - Binder|Jun 2023|
|Jul 2023|AlphaDroid|KoysX|[Download](https://github.com/KoysX/treble_alpha_gsi/releases)| [GitHub](https://github.com/KoysX/treble_alpha_gsi)|ARM64|Jun 2023|
|Jun 2023|BiancaProject|ItzKaguya|[Telegram](https://t.me/shirayuki_plygrnd) / [Download](https://sourceforge.net/projects/itzkaguya-gsi/files/BiancaProject/)|[GitHub](https://github.com/BiancaProject)|ARM64|May 2023|
|Jun 2023|LeaOS (AOSP)|Iceows|[Telegram](https://t.me/leaos_group) / [Downloads](https://sourceforge.net/projects/altairfr-huawei/files/TrebleDroid-GSI/)|[GitHub](https://github.com/Iceows/aosp_patches_leaos/tree/android-13)|ARM64|Jul 2023|
|May 2023|RisingOS|Ahnet|[Telegram](https://t.me/ahnetgsi) / [Download](https://github.com/ahnet-69/treble_rising/releases)|[GitHub](https://github.com/ahnet-69/treble_rising)|ARM64|May 2023|
|May 2023|LMODroid|Lynix|[Download](https://github.com/ItsLynix/pineapple1/releases/tag/LMOdroid) / [Telegram](https://t.me/lynixsuddenlypineapples/)|[GitHub](https://github.com/ItsLynix/pineapple1/releases/tag/LMOdroid)|ARM64|May 2023|
|Mar 2023|VoltageOS|Soli|[Download](https://github.com/Soli666/VoltageOS-GSI/releases) |[GitHub](https://github.com/Soli666)|ARM64 - Binder|Feb 2023|
|Dec 2022|RiceDroid|Lynix|[Telegram](https://t.me/lynixgsi/) / [Downloads](https://sourceforge.net/projects/lynixgsiprojects/files/A13/RiceDroid/)|[GitHub](https://github.com/universalx-devs/rice_treble)|ARM64|Dec 2022|
|Dec 2022|Bliss OS|Nazim|[Telegram](https://t.me/naz_dev) / [Download](https://sourceforge.net/projects/gsi-projects/files/A13/BlissOS/v16.2/24122022/)| [GitHub](https://github.com/naz664/)|ARM64|Dec 2022|
|Nov 2022|YAAP|Lynix|[Telegram](https://t.me/lynixgsi/) / [Downloads](https://sourceforge.net/projects/lynixgsiprojects/files/A13/YAAP/29102022)|[GitHub](https://github.com/ItsLynix/multi_patch)|ARM64 - Binder|Oct 2022|


## Official Android 12/12L
|Updated|Image|Maintainer|Links|Sources|Architecture|Security|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|Sept 2023|LeOS 19.1|Harvey186| [Downloads](https://drive.proton.me/urls/JF352AYSS4#YkXliW8T03Cp) / [Telegram](https://t.me/LeOS_Support)|[GitHub](https://github.com/LeOS-GSI/LeOS-S-patches)|SAR|ARM64 - Binder|Sept 2023|
|Nov 2022|AOSP 12.1|Phhusson|[Downloads](https://github.com/phhusson/treble_experimentations/releases)|[GitHub](https://github.com/phhusson/treble_experimentations)|SAR|ARM64 - Binder|Jul 2022|
|Oct 2022|Corvus OS|TipzTeam2|[XDA](https://forum.xda-developers.com/t/gsi-beta-12-phh-corvusos-v1-0-thebeginning.4415529/) / [Telegram](https://t.me/CorvusGSI) / [Downloads](https://sourceforge.net/projects/tipzbuilds/files/GSIs/CorvusROM/Unofficial/20221008/)|[GitLab](https://gitlab.com/TipzTeam/vendor_generify)|ARM64|Jul 2022|
|Aug 2022|Ancient OS|Nazim|[Telegram](https://t.me/naz_dev/)/[Downloads](https://sourceforge.net/projects/ancientrom/files/gsi/V6.4/)|-|ARM64 - Binder|August 2022|
|Aug 2022|LeOS (S) discontinued|Harvey186|[XDA](https://forum.xda-developers.com/t/aosp-12-0-leos-ungoogled-gsi.4356501/) / [Downloads](https://leos-cloud.de/s/JFrFgLgSSTEMtmL?path=%2FLeOS-S-discontinued) / [Telegram](https://t.me/LeOS_Support)|-|ARM64 - Binder|August 2022|
|Jul 2022|KaleidoscopeOS|alk3p|[Downloads](https://kaleidoscope.ink/download.html?device=meowmobile/treble)|-|ARM64|Jul 2022|
|Jun 2022|DescendantOS|Dil3mm4|[Telegram](https://t.me/joinchat/UVg3KMbRfu4cV2lp) / [Downloads](https://downloads.descendant.me/)|[GitHub](https://github.com/Descendant/manifest)|ARM64|May 2022|
|Jun 2022|StatiXOS|StatiX Team|[Telegram](https://t.me/StatiXOSReleases) / [Downloads](https://downloads.statixos.com/12-GSI/)|[GitHub](https://github.com/StatiXOS/android_manifest)|ARM64|Jun 2022|

## Unofficial Android 12/12L	
|Updated|Image|Maintainer|Links|Sources|Architecture|Security|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|Aug 2023|SuperiorOS|ChonDoe|[Download](https://github.com/ChonDoit/treble_superior_patches/releases/tag/A12L)|[GitHub](https://github.com/ChonDoit/treble_superior_patches/tree/12L)|-|ARM 64|Jul 2023|
|Jun 2023|Pixel Experience 12 |MeowIce| [Download](https://sourceforge.net/projects/meowice-gsi/files/Pixel%20Experience%2012/) / [Telegram](https://t.me/meowicegsi)|-|SaR|ARM64|
|Nov 2022|Pixel Experience 12|ponces|[XDA](https://forum.xda-developers.com/t/gsi-unofficial-beta-12-pixel-experience.4354695/) / [Base](https://github.com/ponces/treble_build_pe/releases/tag/v416) / [Plus](https://github.com/ponces/treble_build_pe/releases/tag/v416-plus) /[Telegram](https://t.me/poncesgsi)|[GitHub](https://github.com/ponces/treble_build_pe)|SAR|ARM64|Nov 2022|
|Oct 2022|Stag OS|TheAtt1la|[Download](https://sourceforge.net/projects/thegsis/files/StagOS/)|-|ARM64|Jul 2022|
|Oct 2022|Evolution X|TheAtt1la|[Download](https://sourceforge.net/projects/thegsis/files/Evolution-X/)|-|ARM64|Aug 2022|
|Oct 2022|Arrow OS|Nazim|[Download](https://sourceforge.net/projects/gsi-projects/files/A12.1/ArrowOS-12.1/19102022/)|-|ARM64 - Binder|Oct 2022|
|Oct 2022|KomodoOS|TheAtt1la|[Download](https://sourceforge.net/projects/thegsis/files/KomodoOS/)|-|ARM64|Aug 2022|
|Oct 2022|crDroid|Nazim|[Telegram](https://t.me/naz_dev/)/[Download](https://sourceforge.net/projects/gsi-projects/files/A12.1/crDroid-8.10/16102022/)|[GitHub](https://github.com/naz664/crDroid_gsi)|ARM64 - Binder|Oct 2022|
|Oct 2022|RiceDroid|TheAtt1la|[Download](https://sourceforge.net/projects/thegsis/files/riceDroid/)|-|ARM64|Aug 2022|
|Oct 2022|Xdroid|TheAtt1la|[Download](https://sourceforge.net/projects/thegsis/files/xdroid/)|-|ARM64|Aug 2022|
|Oct 2022|PixysOS|TheAtt1la|[Download](https://sourceforge.net/projects/thegsis/files/PixysOS/)|-|ARM64|Aug 2022|
|Oct 2022|Nitrogen OS|TheAtt1la|[Download](https://sourceforge.net/projects/thegsis/files/NitrogenOS/)|-|ARM64|Aug 2022|
|Sept 2022|ProjectBlaze|j7b3y|[Download](https://sourceforge.net/projects/any-artifact/files/GSI/ProjectBlaze/)|[GitHub](https://github.com/j7b3y/blaze_patches_unified)|ARM64|Sept 2022|
|Sept 2022|Xdroid|Nazim|[Telegram](https://t.me/naz_dev/)/[Download](https://github.com/naz664/xdroid_gsi/releases/tag/v1)|[GitHub](https://github.com/naz664/xdroid_gsi)|ARM64 - Binder|Aug 2022|
|Aug 2022|ProtonAOSP|Haridhayal|[Telegram](https://t.me/c/1772196556/5526)/[Download](https://github.com/haridhayal11/treble_proton_aosp/releases/tag/v415-21-08-2022)|[GitHub](https://github.com/haridhayal11/treble_proton_aosp)|ARM64|Jul 2022|
|Aug 2022|Awaken OS|ChonDoe|[Telegram](https://t.me/elranchodecornelio/175)/[Download](https://xiaomemeindex.com/treble/?dir=Awaken)|-|ARM64|Aug 2022|
|Aug 2022|Spark OS|Nazim|[Telegram](https://t.me/naz_dev/) /[Download](https://sourceforge.net/projects/gsi-projects/files/v415-Aug/SparkOS-12.6-Experimental/)|-|ARM64- Binder|Aug 2022|
|Aug 2022|Superior OS|ChonDoe|[Telegram](https://t.me/elranchodecornelio/174)/[Download](https://xiaomemeindex.com/treble/?dir=Superior/12L)|-|ARM64|Aug 2022|
|Aug 2022|Cherish OS|ChonDoe|[Telegram](https://t.me/elranchodecornelio/173)/ [Download](https://xiaomemeindex.com/treble/?dir=Cherish)|-|ARM64|Jul 2022|
|Aug 2022|dotOS|AngelaCool|[Download](https://sourceforge.net/projects/dotos-6-0-phh-gsi/files/)|[GitHub](https://github.com/AngelaCooljx/treble_build_pe)|ARM64|Jul 2022|
|Jul 2022|Miku UI|xiaoleGun|[Download](https://github.com/xiaoleGun/treble_build_miku/releases)|[GitHub](https://github.com/xiaoleGun/treble_build_miku)|ARM64|Jul 2022|
|Jan 2022|OctaviOS|Yillié|[Telegram](https://t.me/dev_yilliee/163)/[Download](https://sourceforge.net/projects/yilliee-projects/files/GSIs/Octavi/v3.2/)|[GitHub](https://github.com/Yilliee/octavi_patches)|ARM64 - Binder|Dec 2021|
|Dec 2021|ProtonAOSP|Amy|[Download](https://sabina.amyrom.ml/phhgsis/protonaosp/)|-|ARM64 - Binder|Dec 2021|
|Dec 2021|exTHmUI (Discontinued)|xiaoleGun|[Telegram](https://t.me/LZYGSI/1851) / [Download](https://pan.xiaolegun.cn/GSI/Phh-Treble/exTHmUI/Android-12-Dev)|-|ARM64|Dec 2021|


## Official Android 11
|Last Updated|Image|Maintainer|Thread/Download|Partition Style|Architecture|
|:-:|:-:|:-:|:-:|:-:|:-:|
|2025|AOSP|Google|[Download](https://ci.android.com/builds/branches/aosp-android11-gsi/grid?)|[Android](https://android.googlesource.com/platform/manifest) / [Build](https://source.android.com/docs/setup/start/initializing)|non-SaR - SaR|ARM64 - X86|Apr 2024|
|Mar 2022|CAOS|eremitein|[XDA](https://forum.xda-developers.com/t/official-aosp-r-mod-caos11.4265059/) / [Telegram](https://t.me/joinchat/CdHnpVThoZCgvPZx7ESNBA) / [Download](https://github.com/eremitein/treble-patches/wiki/CAOS11-Project)|non-SaR - SaR|arm - arm64 - binder|
|Dec 2021|Corvus OS|TipzTeam1|[XDA](https://forum.xda-developers.com/t/gsi-alpha-11-phh-corvus-v12-5-xmas.4212765/) / [Telegram](https://t.me/CorvusGSI) / [Download](https://sourceforge.net/projects/tipzbuilds/files/GSIs/CorvusROM/)|non-SaR - SaR|arm - arm64 - binder|
|Oct 2021|Dot OS|Community|[Website](https://www.droidontime.com/) / [Telegram](https://telegram.me/dotos) / [Download](https://www.droidontime.com/devices) |non-SaR - SaR|arm - arm64 - binder|
|Oct 2021|AOSP|Phhusson|[Telegram](https://t.me/phhtreble) / [Download](https://github.com/phhusson/treble_experimentations/releases/tag/v313)|non-SaR - SaR|arm - arm64 - binder|
|Sept 2021|OctaviOS|Yilliee|[Website](https://octavi-os.com/) / [Telegram](http://t.me/octavigsi) / [Download](https://downloads.octavi-os.com/?dir=GSI)|non-SaR - SaR|arm - arm64 - binder|
|Sept 2021|Descendant 11.5|Dil3mm4|[Download](https://downloads.descendant.me/)|non-SaR - SaR|arm64|
|Aug 2021|NusantaraProject|wulan17|[Telegram](https://t.me/NusantaraUpdates/1634) / [Download](https://www.pling.com/p/1438186/)|non-SaR - SaR|arm - arm64 - binder|
|Aug 2021|PixelBlaster-OS 2.5|TipzTeam1|[Telegram](https://t.me/PixelBlasterUpdates/94) / [Download](https://sourceforge.net/projects/tipzbuilds/files/GSIs/PixelBlasterOS/20210805/PixelBlaster_2.5_treble_arm64_ab-11.0-20210805-0215-OFFICIAL.img.xz/download)|SaR|arm64|
|Jun 2021|Ancient OS|ankitkene|[Telegram](https://t.me/ancientofficialgsi) / [Download](https://sourceforge.net/projects/ancientrom/files/gsi/)|non-SaR - SaR|arm - arm64 - binder|
|May 2021|Havoc|Braialindo|[Download](https://download.havoc-os.com/)/[Telegram](https://t.me/havocgsi)|non-SaR - SaR|arm - arm64 - binder|
|May 2021|BlissROMs|eremitein|[Telegram](https://t.me/joinchat/CdHnpVThoZCgvPZx7ESNBA) / [Download](https://github.com/eremitein/treble-patches/wiki/BLESS11-Project)|non-SaR - SaR|arm - arm64 - binder|
|Apr 2021|CherishOS 2.6|Braialindo|[Website](https://cherishos.com/) /[Telegram](https://t.me/treblechat) / [Download](https://sourceforge.net/projects/braiagsi/files/CherishOS/)|non-SaR - SaR|arm - arm64 - binder|

## Unofficial Android 11
|Last Updated|ROM|Maintainer|Thread/Download|Partition Style|Architecture|
|:-:|:-:|:-:|:-:|:-:|:-:|
|Jan 2024|LineageOS 18.1|AndyYan|[Download](https://sourceforge.net/projects/andyyan-gsi/files/lineage-18.x/)|[GitHub](https://github.com/AndyCGYan/lineage_build_unified/tree/lineage-18.1)|non-SaR - SaR|ARM - ARM64 - Binder|Jan 2024|
|Sept 2023|SuperiorOS|ChonDoe|[Download](https://github.com/ChonDoit/treble_superior_patches/releases/tag/A11)|[GitHub](https://github.com/ChonDoit/treble_superior_patches/tree/12L)|SAR|ARM 64|Sept 2023|
|Jun 2023|LineageOS 18.1|MeowIce| [Download](https://sourceforge.net/projects/meowice-gsi/files/LineageOS/) / [Telegram](https://t.me/meowicegsi)|-|SaR|ARM64|
|Jun 2023|LeOS (R)|harvey186|[Info](https://t.me/LeOS_Support) / [Download](https://drive.proton.me/urls/JF352AYSS4#YkXliW8T03Cp)|[GitHub](https://github.com/LeOS-GSI/aosp_patches_leaos)|non-SaR - SaR|ARM - ARM64 - Binder|
|Oct 2022|FLOS (A11)|Chondoe|[Download](https://github.com/ChonDoit/treble_flos_patches/releases/tag/A11)/[Telegram](https://t.me/elranchodecornelio/187)|[GitHub](https://github.com/ChonDoit/treble_flos_patches/tree/11)|SaR|ARM64|
|Mar 2022|LineageOS R Mod|eremitein|[Telegram](https://t.me/joinchat/CdHnpVThoZCgvPZx7ESNBA) / [Download](https://github.com/eremitein/treble-patches/wiki/LiR-Project)|non-SaR - SaR|arm - arm64 - binder|
|Mar 2022|crDroid R Mod|eremitein|[Telegram](https://t.me/joinchat/CdHnpVThoZCgvPZx7ESNBA) / [Download](https://github.com/eremitein/treble-patches/wiki/crDRom11-Project)|non-SaR - SaR|arm - arm64 - binder|
|Dec 2021|exTHmUI Discontinued|xiaoleGun|[Telegram](https://t.me/LZYGSI/1837) / [Download](https://pan.xiaolegun.cn/GSI/Phh-Treble/exTHmUI)|SaR|arm64|
|Oct 2021|Pixel Experience/Plus|ponces|[XDA](https://forum.xda-developers.com/t/gsi-unofficial-11-pixel-experience.4269051/) / [Download](https://github.com/ponces/treble_build_pe/releases)|non-SaR - SaR|arm - arm64 - binder|
|May 2021|Firmware collection|Igor-s7|[Telegram](https://t.me/Ambergsi) / [Download](https://sourceforge.net/projects/amber-gsi/files/)|non-SaR - SaR|arm - arm64 - binder|
|May 2021|Firmware collection|Braialindo|[Telegram](https://t.me/treblechat) / [Download](https://sourceforge.net/projects/braiagsi/files/)|non-SaR - SaR|arm64 - binder|

## Official Android 10
|Last Updated |ROM|Maintainer|Thread/Download|Partition Style|Architecture|
|:-:|:-:|:-:|:-:|:-:|:-:|
|Mar 2024|AOSP|Google|[Download](https://ci.android.com/builds/branches/aosp-android10-gsi/grid?)|non-SaR - SaR|ARM64 - X86|
|Nov 2023|/e/ OS|[e Foundation](https://e.foundation/)|[Installation](https://doc.e.foundation/how-tos/install-GSI)|non-SaR - SaR|ARM - ARM64 - Binder|
|Mar 2023|AOSP 10| Google | [Download](https://ci.android.com/builds/branches/aosp-android10-gsi/grid?)|non-SaR - SaR| ARM64 - X86|
|Dec 2020|Havoc| skulshady, zenixxx|[Download](https://sourceforge.net/projects/havoc-os/files/) |non-SaR - SaR|arm - arm64 - binder|
|Oct 2020|CAOS|eremitein|[XDA](https://forum.xda-developers.com/t/official-aosp-q-mod-caos.4137289/) / [Telegram](https://t.me/joinchat/CdHnpVThoZCgvPZx7ESNBA) / [Download](https://github.com/eremitein/treble-patches/wiki/CAOS-Project)|non-SaR - SaR|arm - arm64 - binder|
|Oct 2020|BlissROMs|eremitein|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/unofficial-blissroms-q-mod-bless-t4138687) / [Telegram](https://t.me/joinchat/CdHnpVThoZCgvPZx7ESNBA) / [Download](https://github.com/eremitein/treble-patches/wiki/BLESS-Project)|non-SaR - SaR|arm - arm64 - binder|
|Aug 2020|AOSP|phhusson|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3992559) / [Download](https://github.com/phhusson/treble_experimentations/releases/tag/v222)|non-SaR - SaR|arm - arm64 - binder|

## Unofficial Android 10
|ROM|Maintainer|Thread/Download|Partition Style|Architecture|
|:-:|:-:|:-:|:-:|:-:|
|LeOS (Q) 23/01/23|harvey186|[Info](https://t.me/LeOS_Support) / [Download](https://drive.proton.me/urls/JF352AYSS4#YkXliW8T03Cp)|non-SaR - SaR|ARM - ARM64 - Binder|
|exTHmUI 23/12/22|xiaoleGun|[Download](https://github.com/exthmui-10-treble/Release/releases)|SAR|ARM64|
|Firmware collection|turbolukex5|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-discussion/-t4003457) / [Telegram](https://t.me/expresslukegsi) / [Download](https://sourceforge.net/projects/expressluke-gsis/files/)|non-SaR - SaR|arm - arm64 - binder|
|Firmware collection|eremitein|[Telegram](https://t.me/joinchat/CdHnpVThoZCgvPZx7ESNBA) / [Download](https://sourceforge.net/projects/treblerom/files/)|non-SaR - SaR|arm - arm64 - binder|
|Firmware collection|Igor-s7|[Download](https://sourceforge.net/projects/amber-gsi/files/)|non-SaR - SaR|arm - arm64 - binder|
|Firmware collection|Trisquel|[Download](https://sourceforge.net/projects/gsi-albus/files/arm64-aonly/android10/)|non-SaR|arm64|
|Firmware collection|Diust|[Download](https://sourceforge.net/projects/androidgsi/files/)|non-SaR - SaR|arm - arm64 - binder|
|LineageOS 17.1|AndyYan|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t4004673) / [Download](https://sourceforge.net/projects/andyyan-gsi/files/lineage-17.x/)|non-SaR - SaR|arm - arm64 - binder|
|Resurrection Remix 8.7.3|RobotHanzo|[Download](https://sourceforge.net/projects/resurrection-remix-q-gsi/files/)|non-SaR - SaR|arm - arm64 - binder|
|POSP|twsunset|[Download](https://drive.google.com/drive/folders/1K3TiZ8QhxaAlyNR6SA5JQyVj2hWO8-Ps)|non-SaR - SaR|arm64|
|Firmware collection|Braialindo|[Download](https://sourceforge.net/projects/braiagsi/files/) / [Telegram](https://t.me/stragoOS)|non-SaR - SaR|arm - arm64 - binder|

## Official Android 9 Pie
|ROM|Maintainer|Thread/Download|Partition Style|Architecture|
|:-:|:-:|:-:|:-:|:-:|
|AOSiP|akhilnarang|[Download](https://sourceforge.net/projects/illusionproject/files/GSI/)|non-SaR - SaR|arm - arm64|
|AOSP|phhusson|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3831915/) / [Download](https://github.com/phhusson/treble_experimentations/releases/tag/v123)|non-SaR - SaR|arm - arm64 - binder|
|AospExtended|EnesSastim|[Download](https://sourceforge.net/projects/aospextended-rom/files/treble_gsi/)|non-SaR - SaR|arm - arm64 - binder|
|ArrowOS|ganesh varma|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3835111/) / [Download](https://sourceforge.net/projects/arrow-os/files/arrow-9.x/GSI/)|non-SaR - SaR|arm64|
|Bliss OS|sixohtew|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3918303/) / [Download](https://sourceforge.net/projects/blissroms/files/GSI/)|non-SaR - SaR|arm - arm64|
|Descendant|Dil3mm4|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3840578/) / [Download](https://github.com/Descendant/InOps/releases)|non-SaR - SaR|arm - arm64|
|EvolutionX|peaktogoo|[Download](https://sourceforge.net/projects/evolution-x/files/GSI/)|non-SaR - SaR|arm - arm64 - binder|
|Havoc-OS|vince31fr|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3930030/)|non-SaR - SaR|arm - arm64 - binder|
|OctopusOS|Deepflex|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3859233/)|non-SaR - SaR|arm - arm64|
|Paranoid Android|joshuous|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3886750/) / [Download](https://androidfilehost.com/?w=files&flid=288192&sort_by=date&sort_dir=DESC)|non-SaR|arm64|
|ProjectTitanium|XTutorials|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3944646/) / [Download](https://sourceforge.net/projects/projecttitanium/files/GSI-Beta/)|non-SaR - SaR|arm64|
|RainOS|yey59|[Download](https://sites.google.com/view/nitros-rom/devices/gsi)|non-SaR - SaR|arm64|
|ResurrectionRemix|mracar|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3891636/) / [Telegram](https://t.me/rrgsi) / [Download](https://get.resurrectionremix.com/?dir=pie/gsi)|non-SaR - SaR|arm - arm64 - binder|
|UltraSuccROM|DanielTheCzlek|[XDA](https://forum.xda-developers.com/android/development/ultraleanrom-lightweight-joke-t3717775/) / [Download](https://androidfilehost.com/?w=files&flid=281786&sort_by=date&sort_dir=DESC)|non-SaR - SaR|arm64|
|ViperOS|peaktogoo|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3895410/) / [Download](https://sourceforge.net/projects/viper-project/files/GSI/)|non-SaR - SaR|arm - arm64|
|ZirconiumAosp|peaktogoo|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3916107/) / [Download](https://sourceforge.net/projects/zirconiumaosp/files/GSI/)|non-SaR - SaR|arm - arm64|

## Unofficial Android 9 Pie
|ROM|Maintainer|Thread/Download|Partition Style|Architecture|
|:-:|:-:|:-:|:-:|:-:|
|AOKP|NFound|[Download](https://androidfilehost.com/?w=files&flid=290688&sort_by=date&sort_dir=DESC)|non-SaR - SaR|arm64|
|AOSP [MicroG]|oF2pks|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3878115/) / [Download](https://androidfilehost.com/?w=files&flid=286761&sort_by=date&sort_dir=DESC)|non-SaR - SaR|arm - arm64 - binder|
|AospExtended|ashu7073|[Download](https://sourceforge.net/projects/aospextended-gsi/files/)|SaR|arm64|
|AospExtended|NFound|[Download](https://androidfilehost.com/?w=files&flid=289419&sort_by=date&sort_dir=DESC)|non-SaR - SaR|arm - arm64|
|BeastROMs|NFound|[Download](https://androidfilehost.com/?w=files&flid=289638&sort_by=date&sort_dir=DESC)|non-SaR - SaR|arm - arm64|
|Benzo Rom|yshalsager|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3837127/)|non-SaR - SaR|arm64|
|BootleggersROM|NFound|[Download](https://androidfilehost.com/?w=files&flid=291038&sort_by=date&sort_dir=DESC)|non-SaR - SaR|arm - arm64|
|BootleggersROM|Technical|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3919828/) / [Download](https://androidfilehost.com/?w=files&flid=292505&sort_by=date&sort_dir=DESC)|non-SaR - SaR|arm64|
|dotOS|ashu7073|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3952035/) / [Download](https://sourceforge.net/projects/dotos-treble/files/)|non-SaR - SaR|arm - arm64 - binder|
|/e/|Phie|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3960376/)|non-SaR - SaR|arm - arm64|
|EvolutionX|turbolukex5|[arm](https://drive.google.com/a/turbox.uk/uc?id=1Xv70rvOJfWtsSOpsgoBOQ8oNv_DHcNsc&export=download) / [arm64](https://drive.google.com/a/turbox.uk/uc?id=1wdqWzQaNg9wOkbxO_9JG4ZSHKtA8cmA5&export=download) / [binder](https://drive.google.com/a/turbox.uk/uc?id=1ZG1fzm6XzhclS7WCk38ub0tiQz-QGecE&export=download)|non-SaR|arm - arm64 - binder|
|EvolutionX|NFound|[Download](https://androidfilehost.com/?w=files&flid=291542&sort_by=date&sort_dir=DESC)|non-SaR - SaR|arm - arm64|
|Havoc-OS|turbolukex5|[arm](https://drive.google.com/a/turbox.uk/uc?id=1GCwWJu_KEJMEltp8RTU9t9lRTCAhxn1O&export=download) / [arm64](https://drive.google.com/a/turbox.uk/uc?id=1xiqS-nWzzqPDdZnaifpihfcuDLIwLvDF&export=download) / [binder](https://drive.google.com/a/turbox.uk/uc?id=1NJ7LV4nxF8Dy0qE1_YXpskA_AqI2bih3&export=download)|non-SaR|arm - arm64 - binder|
|Havoc-OS|NFound|[Download](https://androidfilehost.com/?w=files&flid=290552&sort_by=date&sort_dir=DESC)|non-SaR - SaR|arm64|
|Havoc-OS|Technical|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3914038/) / [Download](https://androidfilehost.com/?w=files&flid=291817&sort_by=date&sort_dir=DESC)|non-SaR - SaR|arm64|
|ion|NFound|[Download](https://androidfilehost.com/?w=files&flid=290933&sort_by=date&sort_dir=DESC)|non-SaR - SaR|arm64|
|LegionOS|NFound|[Download](https://androidfilehost.com/?w=files&flid=292989&sort_by=date&sort_dir=DESC)|non-SaR|arm64|
|LineageOS|AndyYan|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3908029/) / [Download](https://sourceforge.net/projects/andyyan-gsi/files/)|non-SaR - SaR|arm - arm64 - binder|
|LineageOS|Deepflex|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3840801/) / [Download](https://mega.nz/#F!3XwFlAaC!VdzCKlrR-f6D-a8oEz9JkQ)|non-SaR - SaR|arm64|
|LiquidRemix|king1990|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3889160/)|non-SaR - SaR|arm - arm64 - binder|
|LLuviaOS|NFound|[Download](https://androidfilehost.com/?w=files&flid=291872&sort_by=date&sort_dir=DESC)|non-SaR - SaR|arm - arm64|
|NitrogenOS|NFound|[Download](https://androidfilehost.com/?w=files&flid=289421&sort_by=date&sort_dir=DESC)|non-SaR - SaR|arm - arm64|
|OmniROM|king1990|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3901305/)|non-SaR - SaR|arm - arm64 - binder|
|Pixel Dust|amarbajpai|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3862484/) / [Download](https://sourceforge.net/projects/pixeldust-treble/files/)|non-SaR - SaR|arm64|
|Pixel Experience|EnesSastim|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3833294/) / [Download](https://github.com/EnesSastim/Downloads/releases)|non-SaR - SaR|arm - arm64 - binder|
|PixelDirty|NFound|[Download](https://androidfilehost.com/?w=files&flid=292133&sort_by=date&sort_dir=DESC)|non-SaR - SaR|arm64|
|POSP|NFound|[Download](https://androidfilehost.com/?w=files&flid=291595&sort_by=date&sort_dir=DESC)|non-SaR - SaR|arm64|
|PrismaOS|NFound|[Download](https://androidfilehost.com/?w=files&flid=293030&sort_by=date&sort_dir=DESC)|non-SaR - SaR|arm - arm64|
|SuperiorOS|NFound|[Download](https://androidfilehost.com/?w=files&flid=291324&sort_by=date&sort_dir=DESC)|non-SaR - SaR|arm - arm64|
|SyberiaOS|NFound|[Download](https://androidfilehost.com/?w=files&flid=289418&sort_by=date&sort_dir=DESC)|non-SaR - SaR|arm - arm64|
|Treble-ized 0s|noobstyle1337|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3835092/) / [Download](https://mega.nz/#F!rBsUyYYC!QlOfpjv7lnhrrgYssjLivA)|non-SaR - SaR|arm64|
|ZirconiumAosp|NFound|[Download](https://androidfilehost.com/?w=files&flid=291634&sort_by=date&sort_dir=DESC)|non-SaR - SaR|arm - arm64|

## OEM Android 9 Pie Ports
|ROM|Maintainer|Thread/Download|Partition Style|Architecture|
|:-:|:-:|:-:|:-:|:-:|
|Android P|erfanoabdi|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3906486/) / [Telegram](https://t.me/ErfanGSIs) / [Download](https://mirrors.lolinet.com/firmware/gsi/)|non-SaR - SaR|arm64|
|Android P (PQ2A)|GabrielHoward|[Telegram](https://t.me/Psemigsi) / [Notes](https://gist.github.com/TheGabrielHoward/71d22d6d7c6bb71d02a37f8cc5dc8d3f) / [Donwload](https://mega.nz/#F!gpp1DQYZ!vLjcKGHvaZL4gqw0QsiAtg)|non-SaR - SaR|arm64|
|ColorOS|ataberkozen|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3919861/) / [Download](https://sourceforge.net/projects/mactavishao-builds/files/GSI/ColorOS%206/)|non-SaR - SaR|arm64|
|RedmagicOS|ataberkozen|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/-t3909798/) / [Download](https://sourceforge.net/projects/mactavishao-builds/files/GSI/Nubia%20-%20RedMagic%20OS/)|non-SaR - SaR|arm64|

## Android 8 Oreo
|ROM|Maintainer|Thread/Download|Partition Style|Architecture|
|:-:|:-:|:-:|:-:|:-:|
|AOSIP|noobstyle1337|[Here](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/aosip-t3792494)|non-SaR - SaR|arm64|
|AOSP 8.1|phhusson|[Here](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/experimental-phh-treble-t3709659)|non-SaR - SaR|arm - arm64|
|AOSP Extended|AryanPatidar|[Here](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/rom-aosp-extended-t3821934)|non-SaR - SaR |arm - arm64|
|AOSP Extended|TingyiChen|[Here](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/rom-aospextended-rom-v5-5-t3797509)|non-SaR|arm64|
|AOKP|sixohtew|[Here](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/aokp-t3772379)|non-SaR - SaR|arm64|
|AquariOS|a1Pha|[Here](https://www.storozhev.net/p20pro/aquarios-system-arm64_aonly_0.1.img)|non-SaR|arm64|
|ArrowOS|bauuuuu|[Here](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/rom-arrowos-gsi-t3819467)|non-SaR - SaR|arm64|
|BootleggersROM|merothh|[Here](https://www.androidfilehost.com/?fid=890278863836285424)|non-SaR|arm64|
|BootleggersROM|dil3mm4|[Here](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/shishufied-bootleggers-2-3-gsi-t3808144)|non-SaR - SaR|arm64|
|CarbonRom|AryanPatidar|[Here](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/rom-carbonrom-noct-t3821947)|non-SaR - SaR |arm - arm64|
|CosmicOS|noobstyle1337|[Here](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/cosmic-ospulsar8-1-0201805243-2-t3794806)|non-SaR - SaR|arm64|
|CrDroid|dil3mm4|[Here](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/official-crdroid-4-4-t3813104)|non-SaR - SaR|arm64|
|dotOS|dotOS Team|[Here](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/official-droidontime-dotos-2-x-t3794338)|non-SaR - SaR|arm64|
|DU|ATechnoHazard|[Here](https://androidfilehost.com/?fid=674106145207487736)|non-SaR|arm64|
|DU|Faiyaz|[Here]( https://drive.google.com/folderview?id=1SsPuw3ZtTvoslJyqwSJsmDQ42qvJvYVN)|non-SaR|arm - arm64|
|DU|MZO|[Here](https://androidfilehost.com/?fid=890129502657595791)|non-SaR|arm64|
|FireHound|ATechnoHazard|[Here](https://basketbuild.com/uploads/devs/ATechnoHazard/FireHound-4.5-UNOFFICIAL-20180430-treble.zip)|non-SaR|arm64|
|Havoc-OS|EnesSastim|[Here](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/rom-havoc-os-8-1-t3819050)|non-SaR|arm64|
|LineageOS|phhusson|[Here](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/lineage-phh-treble-t3767690)|non-SaR - SaR|arm - arm64|
|LineageOS|iamsaalim|[XDA](https://forum.xda-developers.com/project-treble/trebleenabled-device-discussion/lineage-iamsaalim-t3938438) / [Download](https://sourceforge.net/projects/lineage-15-1-gsi/files/)|non-SaR - SaR|arm - arm64|
|OmniROM|planetera|[Here](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/rom-omnirom-8-1-t3824159)|non-SaR|arm64|
|OmniROM Treskmod|Letzen|[Here](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/rom-8-1-omnirom-treskmod-t3818188)|non-SaR|arm64|
|Resurrection Remix|mracar|[Here](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/gsi-resurrection-remix-o-6-1-0-t3811299)|non-SaR - SaR|arm - arm64|
|Resurrection Remix|phhusson|[Here](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/resurrection-remix-phh-treble-t3767688)|non-SaR - SaR|arm - arm64|
|Resurrection Remix|pchatzop|[Here](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/unofficial-treble-enabled-resurrection-t3761279)|non-SaR - SaR|arm - arm64|
|Pixel Experience|jhenrique09|[Here](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/8-1-0-pixel-experience-t3796011)|non-SaR - SaR|arm64|
|XenonHD|yshalsager|[Here](https://forum.xda-developers.com/project-treble/trebleenabled-device-development/8-1-0-xenonhd-t3800543)|non-SaR - SaR|arm - arm64|

</details>

<details>
<summary><i><b>List Maintainence Practices</b></i></summary>

1. List should be sorted by update time.
2. Outdated = not updated in 2 months.
3. Outdated GSI's are transferred to legacy whether or not they are still being maintained is not taken into account.
4. GSI's that are not Outdated should not be transferred to legacy whether or not they are still being maintained is not taken into account.
5. If only a single GSI in a column has been Outdated, it shall remain in the column & Rule 3 would not apply here.
6. Do not add any Telegram channels to the Wiki.
</details>