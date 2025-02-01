# Device

Summary of what works and doesn't

## Steps to install

* Make sure you have a way to revert back to stock firmware if needed (this usually goes without saying).
* Make sure to unlock your A20s bootloader **(This will wipe all data so make sure to backup first)**

    * Connect your device to a Wi-Fi network
    * Open Settings>About Phone>Software Information>Tap Build Number 7 times
    * Authenticate with your lock screen method or fingerprint if asked
    * Go back, then open Developer options
    * Enable USB Debugging>Press OK when a dialog box appears
    * Enable OEM unlocking>Press OK when a dialog box appears too
    * Long press the power button>Tap Power Off twice then wait for phone to vibrate or screen to become fully dim to make sure the phone is fully off
    * Connect one side of the USB cable to a PC then keep pressing both volume buttons (don't press the power button yet) and connect the other side of the USB cable to your phone
    * Let go of all buttons when the screen turns on and you see the warning about custom binaries
    * Long press volume up button for about 7 seconds then let go of it
    * Press volume up once to confirm bootloader unlocking process **(This will erase all the data in the phone so BE SURE to make a BACKUP first)**


* Download a **GSI**, and make sure it's **ARM64 A/B vndklite**

    * You may also download Gapps GSIs if you want, but I don't know if the `system` partition on this device will allow for this.
    * The maximum size for a GSI as I tested was **2.3GB**, others larger may or may not work, haven't tested.

* Download **heimdall-flash** package, if you are on fedora (which I recommend), you can just do that:
```
sudo dnf install heimdall
```

* Prepare your GSI by storing it alongwith an **empty vbmeta** (to disable secure boot verification) in a folder, let's say the folder will be called `a20s_gsi`, you may create that folder in your home directory by running the following commands:
```
cd ~
mkdir a20s_gsi
cd a20s_gsi
```

* Copy your **GSI file** into that folder, you may just use the graphical file manager to simplify that process, and rename it `gsi.img`
* Copy the **empty vbmeta image** file `avbnull.img` file into the **same folder as above** (you may download this file from [here](https://drive.google.com/file/d/16xBFnIqcYZd8N0zqdhIk8kd_Bi-Lbxw6/view?usp=sharing) if you don't have it)
* Fully power down your phone (long press power button and tap "power off" twice, then wait for screen to be fully dim and for the device to viberate).
* Reboot into **recovery mode**, and do a **factory reset** and **erase cache partition**, then choose **power off**
* Boot into **download mode** (long press **both volume buttons** then **connect usb cable** then **let go of all buttons when the screen turns on**)
* Press **volume up** once to **confirm** going into **DL mode**
* Connect your phone into your pc and run
```
heimdall detect
```
this should give device detected.

* Start a **terminal** in the **same directory you created earlier in this guide** (in this case it's the `a20s_gsi` folder) and **run the following commands**:
```
heimdall flash --SYSTEM gsi.img --VBMETA avbnull.img
```

* where of course `gsi.img` should be the **gsi file**
* and `avbnull.img` is the **empty vbmeta image file**
* Press enter, wait for it to reach 100% for both SYSTEM and VBMETA, once completed, your phone will reboot, enjoy!


## Hardware support

## Android 13

| Component                 |      Comment                                              |
|---------------------------|-----------------------------------------------------------|
| Camera                    | Works                                                     |
| Speaker / Mic             | Works                                                     |
| Bluetooth                 | Works (and BT Audio works too)                            |
| WiFi                      | Works                                                     |
| SIM / Mobile Data / Voice | Works (To hear the other side in call you have to enable some setting under Phh Settings>Misc settings under telephony settings)                                                    |
| VoLTE                     | Not working, works in stock FW, Might work if you [create an overlay](https://github.com/TrebleDroid/treble_experimentations/wiki/How-to-create-an-overlay%3F)                                             |
| Fingerprint               | Works                                                     |
| Offline Charging          | Untested                                                  |
| Fast Charging             | Works                                                     |
| Screen mirroring (Cast)   | Doesn't work                                              |
| SD Card                   | Works                                                     |
| MTP (Connection to PC via Cable) and other connection modes | Only options File Transfer and PTP don't work, USB Tethering and MIDI work properly                             |
| ADB (via Wi-Fi or USB)                          | Works                                                          |
| Other feature             | To be tested                                              |
---

Tested By: **InsertX2k** - On **SM-A207F/DS(EGY)**, Build Number - **A207FXXS5CWF1**

GSI Tested: [LineageOS 20.0 TD-Based](https://sourceforge.net/projects/andyyan-gsi/files/lineage-20-td/lineage-20.0-20241118-UNOFFICIAL-arm64_bvN-vndklite.img.gz/download) (arm64 a/b vndklite GSI)

## Android 14

This device booted properly on Android 14 TrebleDroid GSI

| Component                 |      Comment                                              |
|---------------------------|-----------------------------------------------------------|
| Camera                    | Works                                                     |
| Speaker / Mic             | Works                                                     |
| Bluetooth                 | Works (and BT Audio works too)                            |
| WiFi                      | Works                                                     |
| SIM / Mobile Data / Voice | Untested                                                  |
| VoLTE                     | Not working, works in stock FW, Might work if you [create an overlay](https://github.com/TrebleDroid/treble_experimentations/wiki/How-to-create-an-overlay%3F)                                             |
| Fingerprint               | Works                                                     |
| Offline Charging          | Untested                                                  |
| Fast Charging             | Works                                                     |
| Screen mirroring (Cast)   | Doesn't work                                              |
| SD Card                   | Works                                                     |
| MTP (Connection to PC via Cable) and other connection modes | Only options File Transfer and PTP don't work, USB Tethering and MIDI work properly                             |
| ADB (via Wi-Fi or USB)                          | Works                                                          |
| Other feature             | To be tested                                              |
---

GSI tested: [android_14.0.0_r27 ci-20240226 TrebleDroid](https://github.com/TrebleDroid/treble_experimentations/releases/download/ci-20240226/system-td-arm64-ab-vndklite-vanilla.img.xz)

## Android 15

Unfortunately, not booting in Android 15 TrebleDroid GSI, this may get fixed in later updates of TD GSIs, but that's what I tested.

GSI tested: [android_15.0.0_r5 ci-20241218](https://github.com/TrebleDroid/treble_experimentations/releases/tag/ci-20241218)