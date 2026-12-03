---
isCurrent: true
needsUpdating: true
competency: ICTICT213
---

# How to Flash `Raspberry Pi OS` and Boot Your Pi

This guide explains how to prepare a microSD card using **Raspberry Pi Imager** and perform the initial boot and configuration on a **Raspberry Pi 4** or **Raspberry Pi 400**.

> [!info] Prerequisites & Hardware
> Before starting, ensure you have:
> - A **microSD card** (minimum 16 GB; 32 GB Class 10 / UHS-1 recommended) and a USB or built-in SD card reader.
> - A **Raspberry Pi 4 Model B** or **Raspberry Pi 400**.
> - Official **USB-C Power Supply** (5.1V / 3.0A). *Avoid standard phone chargers, which cause under-voltage throttling.*
> - **Micro-HDMI to HDMI cable** connected to a monitor.
> - **USB Mouse and Keyboard** (for Raspberry Pi 4; the Pi 400 has an integrated keyboard).

---

## Step 1: Install Raspberry Pi Imager (Host OS Specific)

Complete the installation step for your specific computer before continuing to Step 2:
- **`Windows`:** Follow [[Installing Raspberry Pi Imager on Windows]]
- **`macOS`:** Follow [[Installing Raspberry Pi Imager on macOS]]
- **`Ubuntu` Linux:** Follow [[Installing Raspberry Pi Imager on Ubuntu]]

---

## Step 2: Configure and Write the OS Image

**Raspberry Pi Imager** uses a multi-stage wizard to download a verified operating system image and inject a `cloud-init` configuration file onto the boot partition. This automates user creation, regional settings, and network provisioning before the first boot.

1. Insert your microSD card into your host computer's card reader.
2. Open **Raspberry Pi Imager**.
3. **Choose Device:** Click **Choose Device** and select either **Raspberry Pi 4** or **Raspberry Pi 400**. *(Note: Both boards share the BCM2711 SoC architecture, though the Pi 400 clocks slightly higher at 1.8 GHz).*
4. **Choose OS:** Click **Choose OS** and select **`Raspberry Pi OS` (64-bit)** (based on `Debian` 13 *Trixie*).
   > [!tip] Browser Note
   > Standard 64-bit `Raspberry Pi OS` images no longer bundle a web browser by default to reduce attack surface. If you require Chromium or Firefox immediately out of the box, select **`Raspberry Pi OS` (Other)** > **`Raspberry Pi OS` Full (64-bit)**.
5. **Choose Storage:** Click **Choose Storage** and select your microSD card from the list.
   > [!danger] Data Loss Warning
   > Writing an OS image performs a raw block-level overwrite, destroying the existing partition table and all data on the target drive. Double-check the drive size and name before proceeding.

> [!example] 📸 Screenshot 1: Imager Main Wizard
> *Capture the Raspberry Pi Imager window showing Device (`Raspberry Pi 4`), Operating System (`Raspberry Pi OS (64-bit)`), and Storage (`Generic MassStorageClass` / SD Card capacity) populated before clicking Next.*

6. **OS Customisation (Pre-Boot Provisioning):** When prompted to apply OS customisation settings, click **Edit Settings** and configure the following tabs:
   - **General Tab:**
     - **Hostname:** Set a unique network identifier (e.g., `pi-student01`).
     - **Username & Password:** Create a local `sudo`-enabled user (e.g., `pi` or your school username). *Modern `Raspberry Pi OS` no longer has a default `pi` user for security reasons.*
     - **Wireless LAN:** Enter your Wi-Fi SSID and Password, and set **Wireless LAN country** to **`AU` (Australia)** so the Wi-Fi regulatory domain enables the correct 5 GHz channels.
     - **Locale Settings:** Set Time zone to **`Australia/Sydney`** (or your local Australian capital) and Keyboard layout to **`us`** (standard Australian QWERTY layout).
   - **Services Tab:**
     - Toggle **Enable SSH** to **On** and select **Use password authentication** (essential if you plan to connect remotely from your laptop later).

> [!example] 📸 Screenshot 2: OS Customisation Dialog
> *Capture the "General" tab of OS Customisation showing `Australia/Sydney` timezone, `us` keyboard layout, and `AU` Wi-Fi country code configured.*

7. **Write and Verify:**
   - Click **Save**, then click **Yes** to apply customisation settings, and **Yes** again to confirm overwriting the SD card.
   - Enter your host computer's administrator password when prompted by the privileged writer helper.
   - Wait for both the **Writing** phase and the **Verifying** phase (SHA-256 checksum validation) to reach 100%.

*Verification:* A confirmation dialogue appears stating the image has been written and verified, and your host OS automatically unmounts the card. Remove the microSD card safely.

---

## Step 3: Hardware Assembly and First Boot

1. **Insert Storage:** With power **disconnected**, slide the microSD card into the spring-loaded slot on the underside of the Raspberry Pi 4 (or the rear slot on the Raspberry Pi 400) with the metal contacts facing the board.
2. **Connect Peripherals:**
   - Plug the micro-HDMI cable into the **HDMI0** port (the port closest to the USB-C power input).
   - Connect your USB mouse and keyboard to the USB 2.0 (black) or USB 3.0 (blue) ports.
3. **Apply Power:** Plug the USB-C power supply into the **PWR IN** port.

*Verification:* The red power LED turns on solid, and the green activity (`ACT`) LED flashes irregularly as the kernel loads. On your monitor, you will see the rainbow GPU test splash screen, followed by an automatic filesystem resize reboot, and finally the **PiXtrix** desktop environment.

---

## Step 4: Post-Boot System Update & Verification

Because `Raspberry Pi OS` uses a rolling daily image build cycle, you should immediately synchronise your local package index and install a web browser if you chose the standard image.

1. Open the **Terminal** by pressing `Ctrl + Alt + T` or clicking the black terminal icon in the top-left panel.
2. Run the following commands to update the package list and upgrade installed packages:
   ```bash
   sudo apt update && sudo apt full-upgrade -y
   ```
3. *(Optional)* If you installed the standard image without a browser, install Chromium:
   ```bash
   sudo apt install -y chromium
   ```
4. Verify your hardware architecture, kernel version, and network IP address:
   ```bash
   uname -a && hostname -I
   ```

*Verification:* The terminal outputs `aarch64` (confirming 64-bit mode) alongside a valid local IPv4 address (e.g., `192.168.1.x` or `10.x.x.x`).