# STEPS TO INSTALL GSI ON A SAMSUNG GALAXY A13 *SM-A135F*
## TESTED WITH: AOSP BY TREBLEDROID, CRDROID, LINEAGEOS 21 TD BY ANDYYAN.
PREREQUISITES: SAMSUNG A13 (SM-A135F) ROOTED WITH MAGISK AND UNLOCKED BOOTLOADER!!! <-- HIGHLY IMPORTANT

### Note: When installing GSI make sure the android version you have flashed on the phone already is lower or the same version of the GSI you are flashing. Thanks to Samsungs binary system, you can only downgrade to a few versions on your binary. If you are on android 12, stay on that and make sure you don't update for full GSI compatibility with GSIs like pixelexperience and SparkOS.

## Note for using Arm64 GSIS with ported vendor
IF YOU WOULD LIKE TO USE AN ARM64 GSI, HEAD OVER TO https://drive.google.com/drive/folders/1-NPRddmPL4XAYNAw9isRQsduvGz1v0Hd?sort=13&direction=a . Default GSI in the zip is AOSP. Replace the system.img with your GSI Of choice, or flash the images in fastboot (with patched recovery)

### Tested on SM-A135F binary version 5.

# **GSI LIST AND USEFUL DOWNLOADS**

[Link to TWRP](https://xdaforums.com/t/recovery-twrp-3-6-11-unofficial-for-samsung-a135f-a13.4485961/)

[Multidisabler download](https://xdaforums.com/attachments/multidisabler-samsung-3-1-zip.5172523/)

[Link to CRDROID Rom](https://github.com/naz664/crDroid_gsi/releases)

[Link to LineageOS (Vanilla) By Andy Yan](https://sourceforge.net/projects/andyyan-gsi/files/lineage-21-td/lineage-21.0-20241118-UNOFFICIAL-a64_bvS.img.gz/download)

[Link to LineageOS (GAPPS) By Andy Yan](https://sourceforge.net/projects/andyyan-gsi/files/lineage-21-td/lineage-21.0-20241118-UNOFFICIAL-a64_bgN-signed.img.gz/download)

[Link to AOSP (Only get arm32_binder64-ab-vanilla.img.xz)](https://github.com/TrebleDroid/treble_experimentations/releases)

# **Disclaimer:**

I am not responsible for lost data, identity theft, lost money, security vulnerabilities, bricked devices or any other hardware or software malfunctions that comes as a result of trying these GSI flashing steps.
BACKUP YOUR DATA AND OLD rom BEFORE trying these steps.

 *
 * Your warranty is now void.
 *
 * We are not responsible for bricked devices, dead SD cards,
 * thermonuclear war or you getting fired because the alarm app failed. Please
 * do some research if you have any concerns about features included in this ROM
 * before flashing it! YOU are choosing to make these modifications, and if
 * you point the finger at us for messing up your device, we will laugh at you. Hard & a lot.
 *
 *

With that out of the way, here are the steps, pretty straightforward.

# **STEPS**

1. Flash TWRP
2. Wipe -> Format Data -> yes -> format the data
3. Main menu -> Reboot -> Recovery
4. Download your GSI of choice and the samsung multidisabler zip.
5. Unzip, transfer to phone and flash your GSI of choice as image to /system in TWRP. (Install Image -> Select your GSI -> System Image -> Swipe and flash)
6. Wipe -> advanced wipe -> Data -> Repair or change FS -> Change to EXT4
7. Reboot recovery
8. Wipe -> Advanced wipe -> data -> repair or change FS -> Change to F2FS then reboot back to recovery
9. Read step 9.1 if you want gapps, otherwise, flash multidisabler, go to wipe menu -> advanced wipe -> select dalvik and cache, then wipe, reboot to system and enjoy your GSI!

9.1 Do the steps from step 9, then in the system, for Gapps on vanilla versions, get microG. It is not complete, but will do the job mostly on systems without GAPPs bundled. Please, do not flash gapps as it will break stuff, fast.

__**10. ENJOY!!!**__

### NOTE: Experimental - some features like calling do not work, I am currently looking for a fix to all mobile data/calling related features. 
Update: Calling/VOLTE shows up but is broken with flossims. I don't recommend using flossims, just use whatsapp or data to call/text. Messaging works though (even though it shows up as not sent).

# **Credits where it is due**

Credits: All GSI devs, phhusson, the whole treble project, Google, Samsung (for the phone, nothing else..), mcrazymanu for the TWRP and magisk for the root step, extra credits goes out to anyone involved in development for this phone/chipset (eg. physwizz)