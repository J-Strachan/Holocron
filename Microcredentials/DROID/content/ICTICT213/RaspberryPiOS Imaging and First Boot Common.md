---
isCurrent: true
needsUpdating: true
competency:
  - ICTICT213
---

# How to Flash `Raspberry Pi OS` and Configure Your Pi (`ICTICT213`)

This guide covers preparing a microSD card using **Raspberry Pi Imager**, performing the initial boot on a **Raspberry Pi 4** or **Raspberry Pi 400**, and completing the mandatory **ICTICT213 (**_**Use computer operating systems and hardware**_**)** configuration, optimisation, and hardware integration requirements for the **Robotics & Mechatronics** stream.

> [!warning] WHS Safety Checks Before Starting (`PE 2` / `KE 8`) Before handling hardware or applying power:
> 
> - Inspect the Raspberry Pi board, microSD card, micro-HDMI lead, and **USB-C Power Supply** (5.1V / 3.0A) for physical damage, frayed cables, or bent pins.
>     
> - Ensure your workstation is dry and clear of conductive metal debris that could short-circuit the exposed GPIO pins on the Raspberry Pi 4.
>     
> - Report any faulty equipment to your assessor immediately before attempting the task.
>     

> [!info] Organisational & Hardware Specifications (`PC 1.2`, `1.3`, `1.4`)
> 
> - **Target Hardware:** `Raspberry Pi 4 Model B` or `Raspberry Pi 400` (ARM64 `aarch64` BCM2711 SoC) + USB Mouse, Keyboard, and HDMI Monitor.
>     
> - **Storage Media:** Minimum 16 GB microSD card (32 GB Class 10 / UHS-1 recommended) + USB/built-in card reader.
>     
> - **Operating System:** `Raspberry Pi OS` (64-bit, `Debian` 13 _Trixie_ base) configured to South Canberra Schools Vocational Training organisational standards (`AU` locale, unique hostname, SSH enabled, non-default local admin user).
>     
> - **Evidence Submission:** Capture all numbered screenshots (`📸`) and terminal outputs for your **Git repository** and **Google Classroom** (`bpkifzza`) assessment portfolio.
>     

## Step 1: Install Raspberry Pi Imager (Host OS Specific)

Complete the installation step for your host workstation before continuing to Step 2:

- **`Windows`:** Follow [[01 - Installing Raspberry Pi Imager on Windows]]
- **`macOS`:** Follow [[02 - Installing Raspberry Pi Imager on macOS]]
- **`Ubuntu` Linux:** Follow [[03 - Installing Raspberry Pi Imager on Ubuntu]]

## Step 2: Configure and Write the OS Image (`PC 1.3`, `2.2`)

**Raspberry Pi Imager** uses a multi-stage wizard to download a verified operating system image and inject a `cloud-init` configuration file onto the boot partition. This automates user creation, regional settings, and network provisioning before the first boot.

1. Insert your microSD card into your host computer's card reader.
2. Open **Raspberry Pi Imager**.
3. **Choose Device:** Click **Choose Device** and select either **Raspberry Pi 4** or **Raspberry Pi 400**.
4. **Choose OS:** Click **Choose OS** and select **`Raspberry Pi OS` (64-bit)** (based on `Debian` 13 _Trixie_).
> [!tip] Browser & Software Note Standard 64-bit `Raspberry Pi OS` images omit a web browser by default to reduce system footprint. If you prefer a browser pre-installed, select **`Raspberry Pi OS` (Other)** > **`Raspberry Pi OS` Full (64-bit)**.
5. **Choose Storage:** Click **Choose Storage** and select your microSD card from the list.
> [!danger] Data Loss Warning Writing an OS image performs a raw block-level overwrite, destroying the existing partition table and all data on the target drive. Double-check the drive size and name before proceeding.

> [!example] 📸 Screenshot 1: Imager Main Wizard (`PC 1.3`) _Capture the Raspberry Pi Imager window showing Device (`Raspberry Pi 4` or `Raspberry Pi 400`), Operating System (`Raspberry Pi OS (64-bit)`), and Storage (SD Card capacity) populated before clicking Next._

6. **OS Customisation (Organisational Requirements — `PC 2.2`):** When prompted to apply OS customisation settings, click **Edit Settings** and configure the following tabs:
    - **General Tab:**
        - **Hostname:** Set a unique network identifier matching your student ID (e.g., `pi-student01`).
		- **Locale Settings:** Set Time zone to **`Australia/Sydney`** (ACT/NSW standard) and Keyboard layout to **`us`** (standard Australian QWERTY layout).
        - **Username & Password:** Create a local `sudo`-enabled user (e.g., your school username). _Do not leave default credentials unconfigured._
        - **Wireless LAN:** When you get to this point, press **Skip Customisation** button.
7. **Write and Verify:**
    - Click **Write**, then click **I understand** to write to the SD card.
    - Enter your host computer's administrator password when prompted by the privileged writer helper.
    - Wait for both the **Writing** phase and the **Verifying** phase (SHA-256 checksum validation) to reach 100%.
_Verification:_ A confirmation dialogue appears stating the image has been written and verified, and your host OS automatically unmounts the card. Remove the microSD card safely.

## Step 3: Hardware Assembly and First Boot (`PC 1.4`, `2.2`, `2.3`)

1. **Insert Storage:** With power **disconnected**, slide the microSD card into the spring-loaded slot on the underside of the Raspberry Pi 4 (or the rear slot on the Raspberry Pi 400) with the metal contacts facing the board.
2. **Connect Peripherals (`KE 9`):**
    - Plug the micro-HDMI cable into the **HDMI0** port (the port closest to the USB-C power input).
    - Connect your USB mouse and keyboard to the USB 2.0 (black) or USB 3.0 (blue) ports.
3. **Apply Power:** Plug the USB-C power supply into the **PWR IN** port.

_Verification:_ The red power LED turns on solid, and the green activity (`ACT`) LED flashes irregularly as the kernel loads. On your monitor, observe the bootloader GPU test splash screen, automatic root filesystem resize reboot, and initial load into the **PiXtrix** desktop environment.

1. **First boot:** When the OS loads up it will ask you to set a few things up. Click Next
2. **Set Country:** Set country to **Australia**. Language to **Australian English**. Timezone to **ACT**. Tick the box next to **Use English Language** and **Use US Keyboard**
3. **Create User:** Create a user with the same name and password that you used previously when creating the Rasp Pi OS image.
4. **Connect to Internet:** Skip this section
5. **Install Browser:** Tick the box next to **Install Chromium**
6. **Update:** Skip this section

> [!example] 📸 Screenshot 3: First Boot Desktop & Hardware Verification (`PC 2.2`, `2.4`) _Capture the `Raspberry Pi OS` desktop after first boot showing the top menu bar, local time (`Australia/Sydney`), and active network connection._

## Step 4: Post-Boot CLI Configuration, Optimisation & Hardware Setup (`Part 2` Assessment Tasks)

Open the **Terminal** (`Ctrl + Alt + T`) to complete the required command-line tasks for **ICTICT213 Part 2**:

### 4.1 Optimise OS Storage & Package Cache (`PC 3.1`)
1. Connect to the **ONE** wifi network as you would on any other device.
2. Record your initial disk space usage before cleanup:
    ```bash
    df -h /
    ```
3. Synchronise the package index, upgrade installed packages, remove orphaned dependencies, and clear cached `.deb` installation files:
    ```bash
    sudo apt update && sudo apt full-upgrade -y
    sudo apt autoremove -y && sudo apt clean
    ```
4. Confirm storage has been cleared by running `df -h /` again and comparing the available space:
    ```bash
    df -h /
    ```

> [!example] 📸 Screenshot 4: Storage Optimisation Before & After (`PC 3.1`) _Capture the terminal output showing `df -h /` before and after running `sudo apt autoremove -y && sudo apt clean`._

### 4.2 Customise CLI Prompt & GUI Appearance via CLI (`PC 2.4`, `3.2`)

1. **Customise the Bash Command Prompt Colour (`PC 3.2`):** Back up `~/.bashrc`, append a custom cyan/green `PS1` prompt colour scheme, and reload your shell:
    ```bash
    cp ~/.bashrc ~/.bashrc.bak
    ```
    
    ```bash
    echo 'export PS1="\[\e[1;36m\]\u@\h\[\e[0m\]:\[\e[1;32m\]\w\[\e[0m\]\$ "' >> ~/.bashrc
    ```
    
    ```bash
    source ~/.bashrc
    ```
    
2. **Customise the Desktop GUI via CLI (`PC 3.2`):** Change the desktop wallpaper via the command line (`pcmanfm`) using an image from `/usr/share/rpd-wallpaper/`:
    ```bash
    ls /usr/share/rpd-wallpaper/
    pcmanfm --set-wallpaper /usr/share/rpd-wallpaper/road.jpg
    ```

> [!example] 📸 Screenshot 5: Customised CLI Prompt & Desktop Wallpaper (`PC 3.2`) _Capture the terminal showing your new coloured command prompt alongside the updated desktop wallpaper applied via CLI._

### 4.3 Install Application Software via CLI (`PC 2.5`)

For the **Robotics & Mechatronics** stream, install **Visual Studio Code** (and Git) directly from the command line:
```bash
sudo apt install -y code git
```

For the **Digital Technology** stream, install **Visual Studio Code** (and Python3) directly from the command line:
```bash
sudo apt install -y code python3
```
##### Use the Visual Studio Code application to install the python extensions.

_(Verification: Run `code --version` and `git --version` in the terminal to confirm installation)._
### 4.4 Configure Hardware Permissions for Arduino Integration (`PC 2.6`, `3.3`)

To allow your user account to communicate with an Arduino microcontroller over USB serial (`/dev/ttyACM0` or `/dev/ttyUSB0`):

1. Add your current user to the `dialout` hardware access group:
    ```bash
    sudo usermod -aG dialout $USER
    ```
2. Plug in your Arduino board via USB and verify kernel driver detection:
    ```bash
    lsusb && ls -l /dev/ttyACM* /dev/ttyUSB* 2>/dev/null
    ```
3. Log out and log back in (or reboot) so the `dialout` group membership takes effect before uploading your Arduino _Blink_ sketch.

> [!example] 📸 Screenshot 6: Software Install & `dialout` Hardware Verification (`PC 2.5`, `2.6`, `3.3`) _Capture the terminal displaying `code --version`, `groups` (confirming `dialout` membership), and `lsusb` showing the connected Arduino device._

## Step 5: Assessor Review & Sign-Off (`PC 3.4`)

Before packing up your workstation:
1. Confirm all 6 screenshots and terminal logs are saved and pushed to your assessment Git repository / uploaded to **Google Classroom** (`bpkifzza`).
2. **Seek Review (`PC 3.4`):** Call your assessor over to inspect your running `Raspberry Pi OS` configuration, demonstrate your CLI customisations, and confirm all assessment actions are complete.
3. Shut down the Raspberry Pi safely before disconnecting power (`sudo shutdown -h now`).