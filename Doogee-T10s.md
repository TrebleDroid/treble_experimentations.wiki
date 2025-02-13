# 📱 Doogee T10s
<!-- e.g. Google Pixel 6a - bluejay -->

The bootloader comes locked. I wrote to their support and they sent me a copy of SPDTool (unisoc flash tool) including their private key used to unlock it. They do not use the "well known" private key as many other unisoc devices.

Files posted here https://xdaforums.com/attachments/androidunlocktool-zip.5994991/ but feel free to message their support yourself.

Additionally, if the tablet does not boot, it can only be recovered with a windows-only tool. More info and stock rom posted in this thread https://xdaforums.com/t/doogee-to-enter-the-tablet-market-with-the-t10.4509573/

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

First OEM unlocking in developer settings, unlock with their patched fastboot from above links etc.


From an earlier try, an android 13 gsi did not even start booting. The latest android 15 gsi worked:

https://github.com/TrebleDroid/treble_experimentations/releases/tag/ci-20250117

```
adb reboot fastboot
fastboot flash system system-td-arm64-ab-vanilla_android.img
fastboot reboot recovery
# do a factory reset via recovery
```

<!-- 
Most modern devices follow the generic procedure using fastboot.

fastboot flash system system-arm64-aonly-gapps-su.img
fastboot -w
fastboot reboot

Include useful info! For example: what to do if the system image is too large.
-->

## ⚙️ Hardware support

| Component                 | Status |      Comment                                              |
|---------------------------|--------|-----------------------------------------------------------|
| Camera                    | ✅    | <!-- Broken due to... -->                                    |
| Speaker / Mic             | ✅    | <!-- See issue #24... -->                                    |
| SIM / Mobile Data / Voice | ❔     | <!-- Untested... -->                                         |
| Bluetooth                 | ❔    | <!-- If you enable... -->                                    |

<!-- 
It's best to include as many components as you can, especially device-specific features like flip-cameras, fans, folding, etc. 

Common components may include: Camera, SIM / Mobile Data / Voice, Speaker / Mic, Bluetooth, NFC, VoLTE, Auxiliary Cameras, Wi-Fi, Sensors.

People are not interested in what works, so put what doesn't work first.
-->

Tested By: @ChristophHaag - T10s(europe) Firmware Version @ 13/02/2025

## ℹ️ Additional Notes

- Note 1
- Note 2
- Note 3

<!-- Additional information that some people might find useful or non-critical issues.

- X feature doesn't work...
- Y might be disabled if...
- Install Z if you want...
--> 

---

Template created by @zguithues and @hackintosh5