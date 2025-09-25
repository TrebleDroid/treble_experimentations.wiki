# Tecno Camon 20 Pro
###### also known as TECNO Camon 20 Pro 4G and TECNO CK7n

Most GSI ROMs work fine as expected.

There are certain ROMs that have issues with this device:
- Project Elixir does not boot successfully when B slot is only flashed
- Some LineageOS builds are unable to get coverage from SIM networks

Tested with crDroid (A13), Evolution X (A13/A14), LineageOS (A14), and Project Elixir (A13)

## Steps to install

* Enable OEM unlock in Developer options then unlock the bootloader
    * *If your TECNO ID has been recently created, you may have to wait for 2 weeks.*
* Reboot into bootloader mode:
    ```
    $ adb reboot bootloader
    ```
* Re-flash the stock `vbmeta.img` with verification disabled:
    ```
    $ fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img
    ```
* Ensure the device is using the A slot, if not, do:
    ```
    $ fastboot --set-active=a
    ```
* Reboot into fastboot mode:
    ```
    $ fastboot reboot fastboot
    ```
* Delete logical partitions used by the stock ROM to free space:
    ```
    $ fastboot delete-logical-partition product_a
    $ fastboot delete-logical-partition system_ext_a
    ```
* Flash the system image with the GSI build you want to put on:
    ```
    $ fastboot flash system gsi.img
    ```

    As an alternative you can flash via TWRP as "System Image" and format data.

## Hardware support

| Component                 |      Comment                                              |
|---------------------------|-----------------------------------------------------------|
| Camera                    | Working                                                   |
| Speaker / Mic             | Working                                                   |
| Bluetooth                 | Working                                                   |
| WiFi                      | Working                                                   |
| SIM / Mobile Data / Voice | Working (needs configuration during setup)                |
| VoLTE                     | Working                                                   |
| Fingerprint               | Not working                                               |
| NFC                       | Working                                                   |
| Fast Charging             | Working                                                   |
| Offline Charging          | Working                                                   |
---

## Tweaks
### Enable VoLTE
Go to Settings -> Phh Treble Settings -> Misc -> Install IMS APK for MediaTek S Vendor
then reboot

Tested By: [borfei](https://github.com/borfei) - TECNO Camon 20 Pro (CK7n-GL), CK7n-H894ABC-T-GL-240218V2320 - Last edited on 09/25/25 - Template created by @zguithues and @hackintosh5