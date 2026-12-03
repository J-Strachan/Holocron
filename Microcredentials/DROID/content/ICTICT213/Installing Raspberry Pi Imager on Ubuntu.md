---
isCurrent: true
needsUpdating: true
competency: ICTICT213
---

# How to Install Raspberry Pi Imager on `Ubuntu`

This guide covers installing **Raspberry Pi Imager** on `Ubuntu` Desktop prior to flashing your microSD card in [[RaspberryPiOS Imaging and First Boot Common]].

> [!note] Why APT/AppImage instead of Snap?
> While `rpi-imager` is available as a Snap package, Snap's strict confinement sandbox frequently blocks raw block-device access (`/dev/sdX` or `/dev/mmcblk0`) or fails to read external `.img` files stored outside your home directory. Installing via **APT** or the official **AppImage** avoids sandbox permission errors.

---

## Method A: Install via APT (Recommended)

1. Open the Terminal (`Ctrl + Alt + T`).
2. Update your local package index and install `rpi-imager`:
   ```bash
   sudo apt update && sudo apt install -y rpi-imager
   ```
3. Launch the application from the terminal or your `Ubuntu` App Grid:
   ```bash
   rpi-imager &
   ```

> [!example] 📸 Screenshot 1: Ubuntu Terminal Installation
> *Capture the Ubuntu terminal showing `sudo apt install -y rpi-imager` completing cleanly.*

---

## Method B: Run via Official AppImage (Latest Release)

Use this method if your `Ubuntu` release carries an older version of `rpi-imager` in its default repositories and you need the latest Imager 2.x wizard features.

1. Download the latest `Raspberry_Pi_Imager-x86_64.AppImage` from `https://www.raspberrypi.com/software/` into your `~/Downloads` folder.
2. Open the Terminal (`Ctrl + Alt + T`) and make the binary executable:
   ```bash
   cd ~/Downloads
   chmod +x Raspberry_Pi_Imager-*.AppImage
   ```
3. Run the AppImage (do **not** prepend `sudo`; Imager uses `pkexec` to elevate only the disk-writing helper when required):
   ```bash
   ./Raspberry_Pi_Imager-*.AppImage
   ```

> [!example] 📸 Screenshot 2: Polkit Authentication Prompt
> *Capture the Ubuntu desktop authentication dialogue (`Authentication Required` via `polkit`) that appears when clicking Write to grant block-device write access.*

*Verification:* Raspberry Pi Imager opens cleanly on your desktop, and your SD card appears under **Choose Storage** (typically listed as `/dev/mmcblk0` or `/dev/sdX`). Return to **Step 2** of [[00 - Raspberry Pi OS Imaging and First Boot (Common Guide)]].