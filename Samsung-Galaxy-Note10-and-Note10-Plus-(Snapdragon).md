> *Disclaimer: This guide is provided as-is. Proceed at your own risk. It’s intended for advanced users only. I am not responsible for any damage caused by following these instructions.*

## Required Files

- **TWRP 3.7.0_12-1:**  
  [Download](https://www.mediafire.com/file/3ji8107l47awuzh/twrp-3.7.0-12-1_afaneh92-d2q.tar/file)
- **vbmeta (patched):**  
  [Download](https://www.mediafire.com/file/4jfwiw7ttiya36w/vbmeta_disabled_n10.tar/file)
- **Odin:**  
  [Download Odin](https://odindownload.com/)
- **Unofficial Lineage ROM:**  
  [Download from SourceForge](https://sourceforge.net/projects/andyyan-gsi/files/lineage-21-td/)
- **ADB Platform Tools:**  
  [Download](https://dl.google.com/android/repository/platform-tools-latest-windows.zip)

## Installation Steps

1. **Unlock Bootloader:**  
   - Enable **OEM Unlocking** in Developer Options.

2. **Enter DOWNLOAD Mode:**  
   - Reboot your device into DOWNLOAD mode. When the flashing warning appears, hold volume up + power

3. **Flash TWRP and vbmeta via Odin:**  
   - Open Odin.  
   - **Important:** Go to the **Options** tab and disable **Auto Reboot**.  
   - Click the **AP** button and select the corresponding `TWRP.tar` file.  
   - Click on **USERDATA** and choose the patched `vbmeta` image.  
   - Once everything is set, click **Start** to begin the flashing process.

4. **Factory Reset via TWRP:**  
   - After Odin finishes, reboot your device into Recovery (TWRP) mode. ( Hold volume down + power)  
   - Navigate to **Wipe** and swipe to perform a Factory Reset.

5. **Transfer the GSI ROM:**  
   - Connect your device to your computer and use ADB:  
     ```bash
     adb push .\lineage-21.0-20xxxx.img /sdcard/
     ```

6. **Install the GSI via TWRP:**  
   - Return to the TWRP main menu.  
   - Tap **Install**.  
   - Select **Install Image** at the bottom, navigate to your SD card, and choose the GSI IMG file.  
   - When prompted, select **System Image** and swipe to confirm the installation.

7. **Reboot:**  
   - Once the installation completes, tap **Reboot System** in TWRP.  
   - *Note: The reboot process may take longer than usual and might appear stalled—please be patient.*

## Hardware Support Status

| Component                     | Status             |
|-------------------------------|--------------------|
| **Camera**                    | Working            |
| **Speaker / Mic**             | Working            |
| **SIM / Mobile Data / Voice** | Working            |
| **Bluetooth / WiFi**          | Working            |
| **Fingerprint**               | Not working        |
| **NFC**                       | Not testing        |

---

**Tested By:** Samuel-TutoRapide – SM-N9750 (TGY – Hong Kong)  
**Firmware Version:** lineage-21.0-20250125  
**Test Date:** 21/02/2024  
*Template originally created by @zguithues and @hackintosh5*
