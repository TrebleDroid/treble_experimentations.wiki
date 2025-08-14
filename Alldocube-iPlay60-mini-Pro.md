# iPlay60miniPro (T812)

- Mediatek G99

# Prepare for Flashing

1. Enable Developer Mode by click on version in Settings>System
2. Under Developer mode, enable OEM Unlock, enable ADB.
3. Disable Screen lock (aka. choose None to remove any lock method)

# Flashing ROM

1. `adb reboot bootloader`
2. Check that you have fastboot drivers

   `fastboot devices`

3. Unlock bootloader

`fastboot flashing unlock`

`fastboot flashing unlock_critical`

4. Flash official ROM's vbmeta.img

`fastboot --disable-verification flash vbmeta vbmeta.img`

5. `fastboot reboot fastboot`

6. `fastboot delete-logical-partition product_a`

7. `fastboot flash system [rom].img`

8. Factory Reset

  - `fastboot -w`
  - or `fastboot erase userdata && fastboot erase metadata`

9 `fastboot reboot`

# Upgrade System

1. `adb reboot fastboot`

2. `fastboot flash system [rom].img`

3. if you're switching between vanilla and gapps varient, or migrate from other GSI ROM, please do wipe

# Restore to Stock

1. check [How to install XML Scatter firmware on Mediatek Devices](https://androidmtk.com/install-xml-scatter-firmware-mediatek)

## Hardware support

| Component                 |      Comment                                              |
|---------------------------|-----------------------------------------------------------|
| Camera                    |Works|
| Speaker / Mic / Calls     |Works|
| Bluetooth                 |Works|
| WiFi                      |Works|
| SIM / Mobile Data / Voice |Not tested|
| VoLTE                     |Not tested|
| Face Recognition          |Works|
| NFC                       |No NFC hardware|
| USB              |Works|
| Accelerometers and other sensors                       |Works|
| GPS              |Works|
| Play Integrity             |MEETS_BASIC_INTEGRITY|

## Tested ROM

Derpfest-16_GSI_treble_arm64-ab_MICROG-Official-20250801.img (Android 16)

Infinity-X-3.1_GSI_treble_arm64-ab_VANILLA-Official-20250812.img (Android 16)

crDroid-11.6_treble_arm64_bgN-ab.img  (Android 15)

crDroid-12.0_GSI_treble_arm64-ab_MICROG-20250802.img (Android 16)

LineageOS-22.2-20250728-GAPPS-EROFS-GSI.img (Android 15)