# [ZTE Blade A73 5G] - [p720s16]

This also applies on Chinese version of this phone indicated as 7541N, 7542N, 7543N, 7545N and 7546N, including following variants:

- ChangXing 50 (畅行50)
- Fresh 50 (小鲜50)
- Voyage 40/40S/41/41S (远航40/40S/41/41S)

For 7160N, you need to flash bootloader images from Chinese version of this phone.

[bootloader_image.zip](https://github.com/user-attachments/files/21060864/bootloader_image.zip)

## Bootloader unlock

Please use ums9620_ZTE_universal.zip from this GitHub releases page: https://github.com/TomKing062/CVE-2022-38694_unlock_bootloader/releases/latest

## Install

1. Unlock the bootloader and enter Fastbootd mode.
2. Delete unnecessary logical partition:
```
fastboot delete-logical-partition system_a-cow
```

3. Flash your favorite GSI image:
```
fastboot flash system path/to/your/gsi/image.img
```

4. Do factory reset under recovery mode and boot the phone.

## Hardware Support (Android 14)

Chinese variant doesn't have NFC hardware, so it cannot be tested.

| Component                 |      Comment                                              |
|---------------------------|-----------------------------------------------------------|
| Camera                    | √                                                         |
| Speaker / Mic             | √                                                         |
| Bluetooth                 | √                                                         |
| WiFi                      | √                                                         |
| SIM / Mobile Data / Voice | √                                                         |
| NFC                       | ?                                                         |
| VoLTE                     | ×                                                         |
| 5G                        | ×                                                         |


## Tested By:

@HikariCalyx @ ZTE ChangXing 50 7543N MyOS13.0.28_7543N_CMGKK @ 25/06/2025

Template created by @zguithues