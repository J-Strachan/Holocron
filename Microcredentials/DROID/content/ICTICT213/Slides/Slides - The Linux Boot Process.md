---
theme: simple
highlightTheme: zenburn
css: css/holocronSlides.css
isCurrent: false
needsUpdating: false
competency:
  - ICTICT213
---

# The Linux Boot Process
### From Power Button to Desktop
**Competency:** ICTICT213

---

## Overview: From Power Button to Desktop

When you press the power button on a Linux computer, a strict chain of **six handoffs** wakes up the hardware, loads the operating system core into memory, and launches your user interface.

* Moves from low-level motherboard firmware up to the login screen
* Acts like a **relay race**: each stage verifies its environment, loads the next piece of software into RAM, and hands over control

---

## The 6-Stage Boot Flow

![[linuxBootProcess.png]]

---

## Stage 1: Firmware Initialisation (BIOS / UEFI)

When electrical power hits the motherboard, the CPU executes low-level firmware stored on a chip on the board itself—either modern **UEFI** (Unified Extensible Firmware Interface) or legacy **BIOS** (Basic Input/Output System).

* **Power-On Self-Test (POST):** Runs diagnostic checks on essential hardware (RAM, CPU, graphics, storage controllers). Critical failures trigger beep codes or diagnostic LEDs.
* **Boot Device Selection:** Checks configured boot priority list (NVMe SSD, USB drive, or network PXE) to locate a bootable storage device.
* **How to verify:** Manufacturer logo or firmware splash screen appears on the monitor without error beeps.

---

## Stage 2: MBR or EFI System Partition (ESP)

Once the firmware chooses the primary boot drive, it inspects the very start of that disk to find the bootloader entry point.

* **Legacy BIOS (MBR):** Reads the first **512 bytes** of the disk—the **Master Boot Record (MBR)**—containing primary partition tables and tiny stage-1 bootloader code.
* **Modern UEFI (ESP):** On modern GPT-partitioned drives, UEFI looks for a dedicated FAT32 partition called the **EFI System Partition (ESP)** (mounted at `/boot/efi` in Linux) and executes an `.efi` binary (e.g., `grubx64.efi`).
* **How to verify:** System transitions smoothly past the motherboard logo without a *"No Bootable Device Found"* error.

---

## Stage 3: The Bootloader (GRUB2)

The MBR or ESP launches the main bootloader—most commonly **GRUB2** (Grand Unified Bootloader version 2).

* **Kernel Selection:** Reads `/boot/grub/grub.cfg` and displays a menu letting you choose between Linux kernel versions, recovery modes, or dual-boot OSs (like Windows).
* **Loading into RAM:** Loads two critical files from `/boot` into RAM:
  * The compressed Linux kernel image (`vmlinuz`)
  * A temporary initial RAM filesystem (`initramfs`)
* **How to verify:** The GRUB menu appears briefly on screen (or boots silently into the distro splash screen) without dropping to a `grub>` rescue shell.

---

## Stage 4: Linux Kernel & `initramfs`

GRUB2 hands full control of the CPU to the Linux kernel, which decompresses itself in memory and takes over direct hardware management.

* **Temporary Filesystem (`initramfs`):** At this instant, the kernel lacks storage drivers for your main SSD (especially with encryption or LVM). It mounts `initramfs` in RAM to access essential drivers.
* **Mounting the Real Root (`/`):** Locates your actual root partition, checks it for filesystem errors, and mounts it as the primary read-only/read-write root filesystem (`/`), discarding `initramfs`.
* **How to verify:** Pressing `Esc` during the boot splash screen reveals scrolling kernel messages showing hardware detection and `Mounted root filesystem`.

---

## Stage 5: The Init System (`systemd`)

Once the real root filesystem is mounted, the kernel launches the very first user-space program: `/sbin/init`.

* On modern distributions (Ubuntu, Fedora, Debian, Arch), this is **systemd**.
* Always assigned Process ID **1** (`PID 1`).
* **Parallel Service Startup:** Unlike older sequential init systems (SysVinit), `systemd` reads unit files and starts background services (daemons)—networking, logging, audio, Bluetooth—**in parallel** to drastically speed up boot times.
* **How to verify:** Running `ps -p 1` in a terminal after logging in confirms `systemd` is running as `PID 1`.

---

## Stage 6: Runlevel / Target & User Login

In the final stage, `systemd` brings the OS to its configured target state (historically known as a *runlevel*) and hands control over to the user.

* **Reaching the Target:**
  * **Servers:** Stop at `multi-user.target` (command-line login).
  * **Desktops:** Proceed to `graphical.target`.
* **Display Manager & Desktop:** `graphical.target` starts the Display Manager (e.g., GDM on GNOME, SDDM on KDE), which launches the graphics server (Wayland or X11), authenticates your password via PAM, and loads your desktop shell.
* **How to verify:** The graphical login prompt accepts your password and loads your desktop environment.

---

## Quick Reference: All 6 Stages

| Stage | Key Component | Location / File | Primary Responsibility |
| :--- | :--- | :--- | :--- |
| **1. Firmware** | BIOS / UEFI | Motherboard ROM chip | Runs POST hardware checks and selects boot drive |
| **2. Disk Boot Sector** | MBR / ESP | Sector 0 or `/boot/efi` | Points firmware to stage-2 bootloader executable |
| **3. Bootloader** | GRUB2 | `/boot/grub/grub.cfg` | Presents OS menu; loads `vmlinuz` & `initramfs` |
| **4. Kernel** | Linux Kernel | `/boot/vmlinuz-*` | Decompresses, loads drivers via `initramfs`, mounts `/` |
| **5. Init System** | `systemd` (`PID 1`) | `/sbin/init` | Launches background system services in parallel |
| **6. Target & Login** | Display Manager | `graphical.target` | Starts graphics server, authenticates user, opens desktop |

---

## Recommended Video Resources

* [**How Does Linux Boot Process Work? — ByteByteGo**](http://www.youtube.com/watch?v=XpFsMB6FoOs) *(4 min 44 sec)*
  * Clear, visual walkthrough of every handoff from BIOS/UEFI through GRUB, the kernel, and `systemd`—ideal for quick revision.
* [**Linux boot process Explained - Animated — Bit Byte Talks**](https://www.youtube.com/watch?v=lLg0dp9Pic8&t=16s) *(12 min 47 sec)*
  * Animated step-by-step visual guide breaking down how each component loads and hands over control during startup.
* [**What are the Steps of the Linux Boot Process? — CBT Nuggets**](http://www.youtube.com/watch?v=sOIOY6Ks0xA) *(10 min 51 sec)*
  * Deeper breakdown explaining bootloaders, kernel files, and init targets in plain language.

---

## Summary & Key Takeaways

* **A 6-stage relay race:**
  **BIOS/UEFI** checks hardware $\rightarrow$ **MBR/ESP** locates bootloader $\rightarrow$ **GRUB2** loads kernel $\rightarrow$ **Kernel** mounts root drive $\rightarrow$ **systemd (`PID 1`)** launches daemons $\rightarrow$ **Targets & Display Managers** open your user session.
* **Why `initramfs` exists:** The kernel needs a mini filesystem in RAM first to load the exact storage drivers required to read your real hard drive.
* **Useful diagnostic commands:**
  * `systemd-analyze` — Shows total boot time broken down by firmware, loader, kernel, and userspace.
  * `dmesg` — Shows raw kernel boot messages.



---
# Questions?

If you have any questions, please ask!

![[contactDetails.png]]
