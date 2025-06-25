# [ZTE Blade A73 5G] - [p720s16]

This also applies on Chinese version of this phone indicated as 7541N, 7542N and 7543N, including following variants:

- ChangXing 50 (畅行50)
- Fresh 50 (小鲜50)
- Voyage 40/40S/41 (远航40/40S/41)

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

