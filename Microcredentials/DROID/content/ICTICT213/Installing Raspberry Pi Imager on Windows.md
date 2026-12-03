---
isCurrent: true
needsUpdating: true
competency: ICTICT213
---

# How to Install Raspberry Pi Imager on `Windows`

This guide covers installing **Raspberry Pi Imager** on `Windows 10` or `Windows 11` prior to flashing your microSD card in [[RaspberryPiOS Imaging and First Boot Common]].

---

## Method A: Install via Windows Package Manager (`winget`) — Recommended

Using `winget` downloads the cryptographically signed installer directly from the official repository without navigating web pages.

1. Right-click the **Start** button and select **Terminal** (or **PowerShell**).
2. Run the installation command:
   ```powershell
   winget install RaspberryPiFoundation.RaspberryPiImager
   ```
3. If prompted to accept the source agreements, type `Y` and press **Enter**.
4. Approve the **User Account Control (UAC)** prompt if requested.

> [!example] 📸 Screenshot 1: Windows Terminal `winget` Output
> *Capture the PowerShell window showing `Successfully installed` after running the `winget` command.*

*Verification:* Open the Start Menu, type `Raspberry Pi Imager`, and verify the application icon appears in the search results.

---

## Method B: Manual Installer Download

Use this method if `winget` is restricted by your school's network policy.

1. Open a web browser and navigate to `https://www.raspberrypi.com/software/`.
2. Click **Download for Windows** to download the `.exe` installer.
3. Open your **Downloads** folder and double-click `imager_x.x.x.exe`.
4. Click **Yes** on the **User Account Control (UAC)** dialogue to allow the installer to run.
5. Follow the setup wizard (**Install** > **Finish**), leaving **Run Raspberry Pi Imager** ticked.

> [!example] 📸 Screenshot 2: Windows UAC & Privileges Note
> *Capture the Windows UAC elevation prompt that appears when the privileged writer helper (`rpi-imager-writer`) requests raw disk access during the Write stage.*

*Verification:* The Raspberry Pi Imager main wizard opens on screen. Return to **Step 2** of [[00 - Raspberry Pi OS Imaging and First Boot (Common Guide)]].