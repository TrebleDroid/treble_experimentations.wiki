# Samsung Galaxy A42

Summary of what works and doesn't

## How to install

1. Unlock bootloader
2. Install latest firmware version (of OneUI) to Android 12. I think to update the kernel so it will boot newer ROMS
3. Flash [TWRP](https://androidfilehost.com/?fid=4279422670115711426) and [VBmeta](https://androidfilehost.com/?fid=10620683726822051824)
4. Reboot into TWRP and follow these:
    - Format Data (you will lose all files)
    - Wipe Davlik, Cache, Data and System
5. Install Dynapatch zip.
6. Choose a GSI image and flash it in System
7. Reboot to System

## Hardware support
Most Hardware will work on most newer ROMs.

## Tested GSI's
| Android Version | Operating System | Status |
| :-------------- | :--------------- | :----- |
| **Android 13**  | Evolution X        ✅   Even Fingerprint sensor works!
|
| **Android 14**  | AOSP             | ✅      |
|                 | Evolution X      | ✅      |
|                 | PixelOS          | ✅      |
| **Android 15**  | AOSP             | ✅      |
|                 | DerpFest         | ✅      |
|                 | Evolution X      | 🟡      | Didnt boot. May just need to try different build.

| **Android 16**  | Evolution X      | 🟡      |
| **LineageOS**   | 20, 21, 22       | 📝      | 
Some others

##Patches Needed:
# These are the patches you will need to enable in phh treble settings to use the GSI on this device:
Samsung Patches:
Alternate audio mode,
Stereo audio mode,
Alternate screen brightness mode,
Perhaps some more I'll have a look.

## Tested by:
- [BIGJ](https://github.com/bigj42)
# Info
- Model number: A426B

***

Template created by @zguithues and @hackintosh5 and updated by @ponces