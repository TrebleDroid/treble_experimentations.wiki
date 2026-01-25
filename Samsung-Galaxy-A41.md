# 📱 Samsung Galaxy A41 - SMA415F



<!-- 
Important device info most people should know.

Device Info (arch, VNDK support):

**System-as-root | VNDK Lite | ARM64**

Hardware status summary or important caveats:

- X doesn't work, but everything else does...
- Y might not boot if...
- Z breaks Y, so...

If someone maintains presets for your device, you can tell people how to apply those. https://github.com/TrebleDroid/treble_presets
-->

## 📃 Steps to install

Follow [this tutorial](https://www.reddit.com/r/samsunggalaxy/comments/1mtd1ma/install_android_16_gsi_on_galaxy_a31_works_for/) for the steps (it's for a Galaxy A31, but it works for the A41 too).

Also, you have to disable DM-Verity for the vbmeta.img using [this tutorial](https://droidwin.com/disable-dm-verity-without-twrp/#Method_2_Disable_DM_Verity_via_Fastboot_Commands). For that, you will need the stock firmware of your phone (for example, mine is [here](https://samfw.com/firmware/SM-A415F/XEF/A415FXXS8DXE2)).

TWRP device tree for the Galaxy A41: [here](https://github.com/Galaxy-MT6768/teamwin_device_samsung_a41xx).

TrebleDroid settings from [there](https://xdaforums.com/t/samsung-galaxy-a41-no-xda-forum-no-community-no-custom-roms.4235551/post-88482327).

<!-- 
Most modern devices follow the generic procedure using fastboot.

fastboot flash system system-arm64-aonly-gapps-su.img
fastboot -w
fastboot reboot

Include useful info! For example: what to do if the system image is too large.
-->

## ⚙️ Hardware support

Issues I noticed:

* no fingerprint reader
* no face recognition
* no auto-brightness
* Always On Display not updating (for example, the hour displayed when the screen is turned off remains the same until the screen is turned back on)
* 48Mpx and wide angle cameras not usable

It's still usable as I run it on my daily phone for three months now!

<!-- 
It's best to include as many components as you can, especially device-specific features like flip-cameras, fans, folding, etc. 

Common components may include: Camera, SIM / Mobile Data / Voice, Speaker / Mic, Bluetooth, NFC, VoLTE, Auxiliary Cameras, Wi-Fi, Sensors.

People are not interested in what works, so put what doesn't work first.
-->

Tested By: @zetiti10 - A415F, LineageOS 20.0 @ 2025

## ℹ️ Additional Notes

- I tried LineageOS 22 (Android 15) but Wi-Fi was broken
- I tried LineageOS 21 (Android 14) but Bluetooth was broken
- I used [Andy Yan's builds](https://sourceforge.net/projects/andyyan-gsi/files/lineage-20-td/): `lineage-20.0-20251021-UNOFFICIAL-arm64_bvN.img`
- Internet issue can be solved with `adb shell settings put global restricted_networking_mode 0`

<!-- Additional information that some people might find useful or non-critical issues.

- X feature doesn't work...
- Y might be disabled if...
- Install Z if you want...
--> 

---

Template created by @zguithues and @hackintosh5