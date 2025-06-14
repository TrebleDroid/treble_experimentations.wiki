# Device: Pixel 9a (tegu)

Summary: Used LineageOS 22 vanilla version on gsi mode but the install process should be the same as installing it completely.

## Steps to install:

Step 1: Download the build (gapps or not your preference :D)

Step 2: Boot the phone into fastboot mode (over hardware buttons or adb)

Step 3: Flash the vbmeta.img. Command: flash vbmeta vbmeta.img (if applicable)

Step 4: Boot into fastbootd mode. Command: fastboot reboot fastboot

Step 5: Erase the current system. Command: fastboot erase system

Step 6: Flash the build you have downloaded. Command: flash system "Name of the build".img

Step 7: Erase userdata. Command: fastboot -w

Step 8: Reboot the phone Command: fastboot reboot

# Hardware support:

* Camera: Works

* Speaker / Mic: Works

* Bluetooth: Works

* WiFi: Works

* SIM / Mobile Data / Voice: Not tested but SIM Card is showing

* VoLTE: Not tested

* Fingerprint: Not Working

* NFC: Works

* Offline Charging: Not tested

* NFC: Works

* Storage connection to PC: Works