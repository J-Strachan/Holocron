---
isCurrent: true
needsUpdating: true
competency: ICTICT213
---

# How to Install Raspberry Pi Imager on `macOS` (`ICTICT213`)

This guide covers installing **Raspberry Pi Imager** and granting the required `macOS` block-device permissions (`PC 2.4`, `2.5`) prior to flashing your microSD card in [[RaspberryPiOS Imaging and First Boot Common]]

## Step 1: Install the Application

1. Open Safari or Chrome and navigate to `https://www.raspberrypi.com/software/`.
2. Click **Download for macOS** to download the universal `.dmg` disk image (supports both Apple Silicon M-series and Intel Macs).
3. Open your **Downloads** folder and double-click `Raspberry Pi Imager.dmg`.
4. In the mounted window, drag the **Raspberry Pi Imager** icon into the **Applications** folder shortcut.

> [!example] 📸 Screenshot M1: macOS DMG Installation (`PC 2.5`) _Capture the mounted `.dmg` window showing the Raspberry Pi Imager icon being dragged into the Applications folder._

5. Eject the **Raspberry Pi Imager** disk image from Finder.
    

## Step 2: Launch and Grant Block-Device Permissions

`macOS` System Integrity Protection restricts standard user applications from writing directly to raw storage blocks (`/dev/rdiskX`).

1. Open **Applications** (or press `Cmd + Space` and type `Raspberry Pi Imager`) and launch the app.
2. When `macOS` displays _"Raspberry Pi Imager is an app downloaded from the internet. Are you sure you want to open it?"_, click **Open**.
3. When selecting your SD card in Imager, a system dialogue will prompt you to approve the background helper (`rpi-imager-writer`) or grant **Full Disk Access** / removable volume access. Enter your `macOS` user password or Touch ID to authorise.

> [!example] 📸 Screenshot M2: macOS Helper Authorisation Dialogue _Capture the macOS authentication / Full Disk Access prompt requesting permission to write to the removable SD card._

_Verification:_ Raspberry Pi Imager opens and lists your inserted microSD card under **Choose Storage** without permission errors. Return to **Step 2** of [[RaspberryPiOS Imaging and First Boot Common]]