# Realme C15 Qualcomm Edition (RMX2195)

This device comes with Snapdragon 460 version of Realme C15 an upgrade from MediaTek variant. Realme UI 1.0 is a very recommended firmware to flash anywhere GSI also latest firmware won't work due of very small size system partitions due of oplus partitions. 

Compatible with ARM64 | A/B only 

## How to install

**Flash TWRP and go to Recovery mode until after boot from TWRP now go to reboot into Fastboot**

Flash your GSI image into Fastboot from 'Platform-tools':

```
fastboot flash system systemgsi-arm64-ab.img
```

After this process now reboot into bootloader and do wipe:

```
fastboot -w
```

Now flash current boot image firmware: (Note: A12 until A14 only to aware bootloop)

```
fastboot flash boot boot-stock.img
```

Now go to "Start" to start boot GSI

## Hardware Support (Android 14)

| Component                 | Status | Comment                                           |
|---------------------------|--------|---------------------------------------------------|
| Wi-Fi                     | ✅ | Working                                               |
| Bluetooth                 | ✅ | Working                                               |
| Speaker                   | ✅ | Working                                               |
| Camera                    | ✅  | Working                                              |
| SIM card / Mobile Data    | ✅  | Working                                              |
| VoLTE                     | ❔ | Not tested                                             |
| Headset                   | ✅ | Working                                               |
| Double tap to wake        | ❌ | Not Working                                           |
| Fingerprint               | ✅ | Working                                               |
| Sensors                   | ✅ | Working                                               |
| Microphone                | ✅ | Working                                               |
| Offline Charging          | ❔ | Not tested                                             |
---
## Important Notes

- For VoLTE who wanted to enable it but depends on your carrier here steps:

  * Phh Treble Settings → IMS → Install APK for Qualcomm Vendor.
  * Reboot.

- 4G was not default as after boot into GSI you seen at 3G but you can switch it back manually at SIM settings

- Maxed out until Android 14 since this device was not booting with Android 15 which is remained stuck on Realme logo due of VNDK29. 

- Lock Screen Status bar padding has issues due of device overlay issue depends what you install GSI ROMs.

## About

Tested by: Kaabii (formerly BorutoGoodman)

Model and Region: RMX2195 (PH - Asia)

Date tested: 14th October 2021

Firmware used: Android 10 | A.37