# Installing GSI on a Samsung Galaxy A12s (Exynos)

## Here is what you need:

- [Super Patch](https://github.com/SUFandom/super-patch)
- [Termux APK](https://github.com/termux/termux-app/releases/latest)
- Samsung A12 Exynos Firmware AP 
- A capable ARM64 Android Device with 8 cores and 4GB of RAM
- Magisk Kitsuned Device (Previously called Magisk Delta) - This is important to not loop back to download
- A reliable Internet and data cable
- Trusty ODIN ready to work
- Physwizz TWRP v5 (For U9, UA, and UB devices) which you can get it on telegram, also for older ones, go to [Exynos 850 Development and Testing Group](https://t.me/a12schat)
- ZArchiver on Google Play
- Laptop that has Intel Core or AMD Athlon or Ryzen (Celeron, Pentium, and Intel N works, but ill label them unreliable to handle multitasks and processing)
- GSI with VNDKLITE (for Zygisk)
- Device with Physwizz Kernel (Enforce/Permissive) (if you want to install Android 14 GSI or Later, or else some features may break)

## Explaination

We are attempting to patch super file to install GSI, as doing the TWRP way wont work, `fastbootd` only works on a very few select handsets, some were successful at installing using fastbootd but few lost their IMEI

## WARNING!!!

If you have successfully installed a GSI, **DO NOT INTERACT WITH PHH TREBLE SETTINGS**, It can cause bootloops, so even if there's no sensor support on the GSI or even VoLTE issue, DO NOT INTERACT WITH PHH Treble Settings, just go download mode and flash another GSI, best to check the Charts below about issues and problems of GSI that works in this particular unit

## Instructions

### A. Patch

1. First copy this code snippet

```
cd ~ && apt update && apt upgrade && apt update && apt install git curl dialog -y && git clone https://github.com/SUFandom/super-patch
```

2. Elevate Permissions of the script to executable and run
```
cd super-patch && chmod +x *.sh && ./builder.sh
```

3. There will be some initialization, after that a disclaimer may pop up, read it and press sure

4. This is the menu were working with it, remember your Target dir

![image](https://github.com/phhusson/treble_experimentations/assets/70519093/1815090f-78bd-4586-bb56-eaf214555f07)

*The target dir mentions where the building takes place, the screenshot sample just shows the WSL directory, for android it would be `/data/data/com.termux/files/home/storage/image_build` which basically means your `/storage/emulated/0/image_build`* (Right now, running my script in WSL is not recommended temporarily)

5. Copy the super.img.lz4 from your magisked AP to the `image_build` dir in /storage/emulated/0

6. Head to Extract AP/Super then you will see this menu

![alt](https://github.com/SUFandom/super-patch/blob/main/media_md/img/image_1.png)

Select Extract Super

7. After that, you are prompted to select where is the GSI you want to install, ignore that because its still has bugs temporarily, wait for the next few updates, just go back

8. On Zarchiver, head to image_build, then delete system.img and product.img, those two contains OneUI files so to actually make the GSI working, those two needs to be gone

9. After that extract the GSI thats proven to work, table very below in this wiki

10. Rename the img to system on the image build dir

11. Go back to termux, then go Build Super

![img](https://github.com/SUFandom/super-patch/blob/main/media_md/img/image3.png)

12. then select build, then select sure

13. Wait for it to finish

14. The script may prompt you to rename the file, go ahead and name it, but do not add spaces and do not add extensions

![img](https://github.com/SUFandom/super-patch/blob/main/media_md/img/image_4.png)

15. After that , the super tar is ready

### B. Flashing it

1. Copy the file tar from image build dir to the PC

2. Ready the ODIN and some Magisked AP just in case

2.1 If your device isnt loaded with TWRP, i suggest do that first, head to the telegram group 

3. Mount the custom super file to AP on ODIN with Auto reboot disabled (IMPORTANT) and NAND erase enabled (ALSO EXTREMELY IMPORTANT)

4. Set device to download mode and plug the device to the PC

5. Start! and wait odin to say PASS!

6. after ODIN says pass!, hold vol down and power to reboot to recovery, it may bootloop once and thats normal

### TWRP

1. After its done bootlooping, go TWRP main menu > Wipe > Data > change file system > ext4 > then reboot to recovery

2.1. after that Main menu > Advanced > Terminal > type multidisabler twice > reboot to recovery > main menu > wipe > change file system of data >  set to f2fs > reboot to recovery again (to disable FBE, but if you want FBE, read 2.2)

2.2. after that Main menu > Wipe > Data > change file system > f2fs > reboot to recovery


3. After that wipe Dalvik cache and /cache then reboot to system


**AND THERE YOU HAVE IT!**


## Problems

If you have issues, talk to us: https://t.me/a12schat

## GSIs that are supported for A12 Exynos

Table Updated: `October 8, 2026 02:50 AM : GMT +8`

| GSI | Maintainer | Suitable for daily use | Root-friendly | Download | Kernel Recommendations |
|:-:|:-:|:-:|:-:|:-:|:-:|
|[LineageOS 20 (Light/TD)](https://sourceforge.net/projects/andyyan-gsi/files/) | AndyYan | ✔️ | ✔️ | [Light Build](https://sourceforge.net/projects/andyyan-gsi/files/lineage-20-light/) / [TD Build](https://sourceforge.net/projects/andyyan-gsi/files/lineage-20-td/) | [Physwizz Kernel](https://t.me/a127f_res/445)
|[LineageOS 21](https://xdaforums.com/t/rom-14-unofficial-volte-lineageos-21-for-samsung-galaxy-a12-sm-a127f-sm-a127m.4804819/) | crsvt | ✔️ | ✔️ | [Download](https://drive.google.com/file/d/1JPxE3KVhJZaf4ffj9bgSqdg0s7fMpQQ2/view?usp=sharing) | Stock/[Physwizz Kernel](https://t.me/a127f_res/445)/[Maowzza](https://t.me/daidozbombdiscussions/282)
|[Evolution X (Android 14/15)](https://github.com/mytja/treble_evo) | mytja |✔️ | ✔️ | [Download](https://github.com/mytja/treble_evo/releases/tag/20250422) / [Mirror](https://git.severkar.eu/mytja/treble_evo/releases) | [Physwizz Kernel](https://t.me/a127f_res/445)
|[Evolution X (Android 16)](https://github.com/Doze-off/EvoX_treble) | Doze-off |✔️ | ✔️ | [Download](https://github.com/Doze-off/EvoX_treble/releases) | Stock/[Physwizz Kernel](https://t.me/a127f_res/445)
|[Evolution X (Android 17)](https://github.com/Kyros70/Evolution_treble)| Kyros75 | ✔️ | ✔️ | [Download](https://github.com/Kyros70/Evolution_treble/releases/latest) | Stock/[Physwizz Kernel](https://t.me/a127f_res/445)/[Maowzza](https://t.me/daidozbombdiscussions/282)
|[crDroid (Android 14)](https://github.com/naz664/crDroid_gsi)| Nazim | ✔️ | ✔️ | [Download](https://github.com/naz664/crDroid_gsi/releases) | Stock/[Physwizz Kernel](https://t.me/a127f_res/445)
|[crDroid (Android 15)](https://github.com/Doze-off/android_crdroid)| Doze-off | ✔️ | ✔️ | [Download](https://github.com/Doze-off/android_crdroid/releases) | Stock/[Physwizz Kernel](https://t.me/a127f_res/445)/[Maowzza](https://t.me/daidozbombdiscussions/282)
|[crDroid (Android 16)](https://github.com/Doze-off/crdroid_gsi_treble)| Doze-off | ✔️ | ✔️ | [Download](https://github.com/Doze-off/crdroid_gsi_treble/releases) | Stock/[Physwizz Kernel](https://t.me/a127f_res/445)/[Maowzza](https://t.me/daidozbombdiscussions/282)
|[Project Infinity X (Android 15/16)](https://github.com/Doze-off/ProjectInfinity-X_gsi)| Doze-off | ✔️ | ✔️ | [Download A15](https://github.com/Doze-off/manifest/releases/latest) / [Download A16](https://github.com/Doze-off/ProjectInfinity-X_gsi/releases/latest) | Stock/[Physwizz Kernel](https://t.me/a127f_res/445)/[Maowzza](https://t.me/daidozbombdiscussions/282)
|[Project Infinity X (Android 17)](https://github.com/Doze-off/ProjectInfinity-X_gsi)| Doze-off | ✔️ | ✔️ | [Download](https://github.com/Doze-off/ProjectInfinity-X_gsi/releases) | Stock/[Physwizz Kernel](https://t.me/a127f_res/445)/[Maowzza](https://t.me/daidozbombdiscussions/282)
|[Lunaris-AOSP (Android 16)](https://github.com/Doze-off/Lunaris-AOSP_gsi)| Doze-off | ✔️ | ✔️ | [Download](https://github.com/Doze-off/Lunaris-AOSP_gsi/releases/latest) | Stock/[Physwizz Kernel](https://t.me/a127f_res/445)/[Maowzza](https://t.me/daidozbombdiscussions/282)
|[AlphaDroid (Android 16)](https://github.com/Doze-off/Alphadroid_gsi)| Doze-off | ✔️ | ✔️ | [Download](https://github.com/Doze-off/Alphadroid_gsi/releases) | Stock/[Physwizz Kernel](https://t.me/a127f_res/445)/[Maowzza](https://t.me/daidozbombdiscussions/282)
|[AviumUI](https://github.com/Doze-off/AviumUI_gsi)| Doze-off | ✔️ | ✔️ | [Download](https://github.com/Doze-off/AviumUI_gsi/releases) | Stock/[Physwizz Kernel](https://t.me/a127f_res/445)/[Maowzza](https://t.me/daidozbombdiscussions/282)
|[Project CiRCLE](https://github.com/Doze-off/Project-CiRCLE_gsi)| Doze-off | ✔️ | ✔️ | [Download](https://github.com/Doze-off/Project-CiRCLE_gsi/releases) | Stock/[Physwizz Kernel](https://t.me/a127f_res/445)/[Maowzza](https://t.me/daidozbombdiscussions/282)
|[RestlessOS](https://github.com/cawilliamson/treble_restlessos)| cawilliamson | ✔️ | ❌ (no root support) | [Download](https://github.com/cawilliamson/treble_restlessos/releases) | Stock/[Physwizz Kernel](https://t.me/a127f_res/445)/[Maowzza](https://t.me/daidozbombdiscussions/282)
|[BestGSI](https://github.com/amintum/BestGSI)| Amintum | ✔️ | ✔️ | [Download](https://github.com/amintum/BestGSI/releases) | Stock/[Physwizz Kernel](https://t.me/a127f_res/445)/[Maowzza](https://t.me/daidozbombdiscussions/282)
|[Pixel Experience](https://forum.xda-developers.com/t/gsi-unofficial-12-pixel-experience.4354695/)| ponces | ✔️ | ❌ (bootlooping) | [Non-Plus](https://github.com/ponces/treble_build_pe/releases/#release-v2023.09.14) / [Plus](https://github.com/ponces/treble_build_pe/releases/#release-v2023.09.14-plus) | [Physwizz Kernel](https://t.me/a127f_res/445)
|[PixelOS (Android 14)](https://github.com/MisterZtr/PixelOS_gsi)| MisterZtr | ✔️ | ✔️ | [Download](https://github.com/MisterZtr/PixelOS_gsi/releases) | [Physwizz Kernel](https://t.me/a127f_res/445)
|[Miku UI (Android 14)](https://github.com/xiaoleGun/treble_build_miku)| xiaoleGun | ✔️ | ✔️ | [Download](https://github.com/xiaoleGun/treble_build_miku/releases) | Stock/[Physwizz Kernel](https://t.me/a127f_res/445)
|[Derpfest (Android 14)](https://github.com/KoysX/treble_DerpFest_GSI)| KoysX | ✔️ | ✔️ | [Download](https://github.com/KoysX/treble_DerpFest_GSI/releases) | Stock/[Physwizz Kernel](https://t.me/a127f_res/445)
|[HorizonDroid](https://t.me/TrebleUniverseChat)| Braia | ✔️ | ✔️ | [Download](https://sourceforge.net/projects/braiagsi/files/HorizonDroid/) | Stock/[Physwizz Kernel](https://t.me/a127f_res/445)|

### Some GSIs that would never work:
- PixelOS (Android 13)
- crDroid (Android 13)
- Evolution X (Android 13)
- LineageOS (Android 14/15)
- Project Elixir
- EverestOS
- Project Shinkai<br>
...and more (to be specified here)

### Reminders:

- Android 15 GSIs would probably bootloop (in my case)
- Some Android 17 GSIs have no GMS (Vanilla build)
- Most GSIs may not work (unlike other android devices)
- If you did the steps right and still not booted, it's a GSI problem
- There may be split archives in the host link, download all 7z files to extract super tarfile<br>
Download them here (Prebuilt): https://terabox.com/s/1kHhDYta9zdd8IwhwvmkxuA