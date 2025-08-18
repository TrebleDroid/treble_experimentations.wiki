1. Unlocked bootloader 
2. Opposite to Sailfish OS here we need latest blobs.Im on Build 62.2.A.0.533.Simply update with EMMA to latest available version.If you dont update ,be prepared for not properly working or not working at all- notification LED,adaptive brightness,fingerprint etc.
3. platform-tools installed and USB Debugging for **adb reboot fastboot** or Vol+ while connecting the cable.When in fastboot you need this driver https://developer.sony.com/file/download/xperia-10-iii-driver.
4. Now we need to flash vbmeta file with this command **fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img**   
[vbmeta.zip](https://github.com/user-attachments/files/21839980/vbmeta.zip)
5. At this point we are ready to flash whatever GSI we like.All tested by me are 100% compatible with our phones: every LineageOS A14/15 by Andy Yan,Iode OS 5.14 A14,VoltageOS 4.5 A15 and my favorite one e/OS/ 3.1 A15 by Color.This GSI is my daily driver as of now with latest version 3.1-a15-20250817-microG-gsi.I also belive almost ALL GSI`s will work !
6. When the GSI is chosen we simply flash it with **fastboot flash system name_of_image.img**
7. Final steps are to erase userdata and reboot.You can choose not to but the results are mixed. **fastboot -w** and then **fastboot reboot**.
8. When new version of your favorite GSI is available and you want to update,simply make "dirty" flash on top of the old one without erasing userdata. **fastboot flash system name_of_image.img**
9. When you wanna test new gsi without loosing data or messing with your daily driver use DSU Sideloader for dual boot!

