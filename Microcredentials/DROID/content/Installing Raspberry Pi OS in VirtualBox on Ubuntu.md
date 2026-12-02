---
isCurrent: true
needsUpdating: true
---
# Installing `Raspberry Pi OS` in VirtualBox on `Ubuntu`

This guide walks you through installing `Raspberry Pi Desktop` for PC and Mac (the x86/64-bit `Debian`-based edition) inside Oracle VirtualBox on an `Ubuntu` host machine, followed by an explanation of the virtualisation and hardware architecture concepts behind the setup.

---

## Part 1: Step-by-Step Installation Guide

### Prerequisites
Before starting, ensure you have:
* An `Ubuntu` host machine (`x86_64` CPU) with at least **8 GB RAM** and **25 GB free disk space**.
* Hardware virtualisation enabled in your computer's UEFI/BIOS (`Intel VT-x` or `AMD-V`).
* Administrative (`sudo`) privileges on your `Ubuntu` host.

---

### Step 1: Install VirtualBox on the `Ubuntu` Host
1. Open the `Ubuntu` Terminal by pressing `Ctrl` + `Alt` + `T`, then update your package list and install VirtualBox along with its Extension Pack:
   ```bash
   sudo apt update && sudo apt install -y virtualbox virtualbox-ext-pack
   ```

   > [!note] Extension Pack Licence Prompt
   > During installation, a prompt will appear in your terminal asking you to accept the VirtualBox PUEL licence for the Extension Pack. Press `Tab` to highlight `<Ok>`, press `Enter`, then select `<Yes>`.

2. Add your `Ubuntu` user account to the `vboxusers` group so your virtual machine can access USB devices if needed later:
   ```bash
   sudo usermod -aG vboxusers $USER
   ```

   > [!example] Screenshot Placeholder 1
   > `Ubuntu` Terminal window showing the completed `virtualbox` installation and `virtualbox --help | head -n 1` version verification output.

   *Verification:* Run `virtualbox --help | head -n 1` to confirm VirtualBox is installed, then **log out and log back in** to your `Ubuntu` session so your new `vboxusers` group membership takes effect.

---

### Step 2: Download the x86 `Raspberry Pi Desktop` ISO
Standard `Raspberry Pi OS` images are compiled for ARM processors (the chips inside physical Raspberry Pi boards) and will not boot in VirtualBox. Instead, you must download the **PC/Mac x86 ISO image**.

1. Open your web browser and navigate to the official Raspberry Pi software archive: `https://downloads.raspberrypi.com/rpd_x86/images/`
2. Open the most recent dated folder and download the `.iso` file (for example, `2022-07-01-raspios-bullseye-i386.iso`).

   > [!example] Screenshot Placeholder 2
   > Web browser on `Ubuntu` showing the `downloads.raspberrypi.com/rpd_x86/images/` directory with the `.iso` file highlighted.

   *Verification:* Open your `~/Downloads` folder (or run `ls -lh ~/Downloads` in the terminal) and confirm the downloaded file ends in `.iso` (not `.img.xz`).

---

### Step 3: Create and Configure Your Virtual Machine
1. Open the `Ubuntu` Activities overview (press the `Super` key), type `VirtualBox`, and press `Enter` to launch **Oracle VM VirtualBox**.
2. Click **New** (`Ctrl` + `N`) and configure the initial settings:
   * **Name:** `Raspberry Pi OS`
   * **ISO Image:** Browse to `~/Downloads` and select the `.iso` file you downloaded in Step 2.
   * **Type:** `Linux`
   * **Version:** Select **Debian (64-bit)** (modern x86 `Raspberry Pi Desktop` releases use a 64-bit Linux kernel with a 32-bit user environment).
   * Tick **Skip Unattended Installation** so you can step through the graphical Raspberry Pi setup wizard manually.

   > [!example] Screenshot Placeholder 3
   > VirtualBox "Create Virtual Machine" window showing Name, ISO Image selected, Type set to `Linux`, Version set to `Debian (64-bit)`, and `Skip Unattended Installation` ticked.

3. Click **Next** to allocate virtual hardware resources:
   * **Base Memory (RAM):** Set to `2048 MB` (2 GB) minimum, or `4096 MB` (4 GB) if your host has 16 GB RAM.
   * **Processors:** `2 CPUs`.
4. Click **Next** to create a virtual hard drive:
   * Select **Create a Virtual Hard Disk Now** and set the size to **20.00 GB** (dynamically allocated).
5. Click **Finish**, then select your new VM in the left sidebar and click **Settings** (`Ctrl` + `S`):
   * Go to **Display** $\rightarrow$ **Screen** and increase **Video Memory** to **128 MB**.
   * Go to **Network** $\rightarrow$ **Adapter 1** and confirm it is attached to **NAT** (this lets your VM share your `Ubuntu` host's internet connection).
   * Click **OK**.

   > [!example] Screenshot Placeholder 4
   > VirtualBox VM Settings $\rightarrow$ Display $\rightarrow$ Screen tab showing Video Memory set to `128 MB`, alongside the VM summary pane.

   *Verification:* Check that the VirtualBox summary pane shows `Debian (64-bit)`, `2048 MB`+ RAM, `128 MB` Video Memory, and your `.iso` attached to the Optical Drive.

---

### Step 4: Install `Raspberry Pi OS` onto the Virtual Disk
1. Select your VM and click **Start**.
2. When the boot menu appears inside the VM window, use your keyboard arrow keys to highlight **Graphical install** and press `Enter`.

   > [!example] Screenshot Placeholder 5
   > `Raspberry Pi Desktop` boot menu inside the VirtualBox window with `Graphical install` highlighted.

3. Follow the on-screen installer prompts:
   * **Select a language & Keyboard layout:** Choose your preferred language and keyboard layout (e.g., `English` and `British English` or `Australian`).
   * **Partition disks:** Select **Guided - use entire disk**, highlight the `VBOX HARDDISK`, choose **All files in one partition**, select **Finish partitioning and write changes to disk**, and confirm **Yes**.

   > [!example] Screenshot Placeholder 6
   > Installer "Partition disks" screen confirming `Guided - use entire disk` on `VBOX HARDDISK`.

   * **Install the GRUB boot loader:** Select **Yes** when asked to install GRUB to the primary drive, and select `/dev/sda` as the installation device.
4. When the installation finishes, click **Continue** to reboot.
   * *Verification:* If the VM reboots back into the installer menu, power off the VM (**Machine** $\rightarrow$ **Close** $\rightarrow$ **Power off**), open **Settings** $\rightarrow$ **Storage**, remove the `.iso` from the virtual optical drive, and click **Start** again.

   > [!example] Screenshot Placeholder 7
   > VirtualBox Settings $\rightarrow$ Storage tab showing the `.iso` removed from the Controller: IDE optical drive so the VM boots directly from the `.vdi` hard disk.

---

### Step 5: Complete First-Boot Setup and Install Guest Additions
1. On first boot into the desktop, complete the **Welcome to Raspberry Pi** wizard:
   * Set your Country, Language, and Timezone.
   * Create your user account and password.
   * Allow the wizard to check for and install system updates.

   > [!example] Screenshot Placeholder 8
   > `Raspberry Pi OS` PIXEL desktop displaying the "Welcome to Raspberry Pi" first-boot setup wizard.

2. To enable automatic screen resizing and smooth mouse integration between `Ubuntu` and your VM, open the Terminal inside the `Raspberry Pi OS` VM (`Ctrl` + `Alt` + `T`) and install **VirtualBox Guest Additions**:
   ```bash
   sudo apt update
   sudo apt install -y build-essential dkms linux-headers-$(uname -r) virtualbox-guest-x11
   sudo reboot
   ```

   > [!example] Screenshot Placeholder 9
   > Resized or full-screen VirtualBox window on `Ubuntu` showing the `Raspberry Pi OS` desktop scaling dynamically after installing `virtualbox-guest-x11`.

   *Verification:* Once the VM reboots, drag the corner of the VirtualBox window (or toggle fullscreen with `Right Ctrl` + `F`). The `Raspberry Pi OS` desktop resolution should automatically resize to fit the window.

---

## Part 2: Technical Theory — How Virtualisation Works Under the Hood

Running `Raspberry Pi OS` inside an `Ubuntu` host involves two core computing concepts: **Type-2 virtualisation** and **CPU Instruction Set Architecture (ISA)**.

### 1. Type-2 Hypervisor Architecture on `Ubuntu`
VirtualBox is a **Type-2 (hosted) hypervisor**. Unlike a Type-1 hypervisor (such as KVM or VMware ESXi running directly on bare-metal server hardware), VirtualBox runs as a standard user-space application on top of your existing `Ubuntu` Linux operating system.

```mermaid
flowchart TD
    Guest["Raspberry Pi OS (Guest OS & Apps)"]
    VHW["Virtual Hardware (Virtual CPU, VDI Disk, NAT)"]
    VBox["Oracle VirtualBox (Type-2 Hypervisor)"]
    Host["Ubuntu Linux (Host OS & Linux Kernel)"]
    PHW["Physical Hardware (x86_64 CPU, RAM, NVMe SSD)"]

    Guest --> VHW
    VHW --> VBox
    VBox --> Host
    Host --> PHW
```

When you install `virtualbox` on `Ubuntu`, **DKMS** (*Dynamic Kernel Module Support*) compiles the `vboxdrv` kernel modules so VirtualBox can communicate safely with the `Ubuntu` Linux kernel. When the guest `Raspberry Pi OS` executes privileged instructions—such as accessing the CPU or writing data to disk—VirtualBox uses hardware-assisted virtualisation (`Intel VT-x` or `AMD-V`) to translate and pass those instructions safely to your physical hardware without letting the VM interfere with your host OS.

### 2. CPU Instruction Set Architecture (ARM vs. `x86_64`)
* **Physical Raspberry Pi Boards (ARM):** Physical Raspberry Pi single-board computers (such as the Pi 4 or Pi 5) use **ARM** processors (`armhf` or `aarch64`), which are built on a Reduced Instruction Set Computing (**RISC**) design.
* **`Ubuntu` Host Computers (`x86_64`):** Standard desktop and laptop PCs running `Ubuntu` use **`x86_64`** processors (Intel or AMD), which are built on a Complex Instruction Set Computing (**CISC**) design.

**Why standard `Raspberry Pi OS` `.img` files fail in VirtualBox:**
VirtualBox is a *virtualiser*, not a full CPU *emulator*. It executes x86 machine code directly on your host CPU for near-native speed. Because an Intel or AMD CPU cannot natively decode ARM machine instructions, attempting to boot a standard physical Raspberry Pi `.img` file in VirtualBox will fail immediately.

**How `Raspberry Pi Desktop` solves this:**
The Raspberry Pi Foundation publishes `Raspberry Pi Desktop` for PC and Mac—a version of `Debian` Linux compiled for **x86/64-bit** processors, layered with the **PIXEL** desktop environment and Raspberry Pi utilities. This provides the same user interface and Linux CLI environment at full hardware speed without needing slow software-based CPU emulation (such as QEMU `qemu-system-aarch64`).

### 3. Virtual Storage, Networking & Display Abstractions
* **VDI (Virtual Disk Image):** The 20 GB virtual hard drive is stored as a single `.vdi` file inside your `Ubuntu` home directory (`~/VirtualBox VMs/`). Because it is *dynamically allocated*, it starts out only a few megabytes in size and expands on your physical SSD only as files are saved inside the VM.
* **NAT (Network Address Translation):** By setting Network Adapter 1 to **NAT**, VirtualBox places the guest behind a virtual router. Outbound packets from `Raspberry Pi OS` are rewritten with your `Ubuntu` host's IP address, allowing the VM to access the internet immediately without requiring a separate IP lease on your local network.
* **Guest Additions (`virtualbox-guest-x11`):** Without dedicated paravirtualised drivers, VirtualBox emulates a basic VESA graphics adapter locked to fixed screen resolutions. Installing `virtualbox-guest-x11` loads kernel modules inside `Raspberry Pi OS` that communicate directly with the VirtualBox window manager to synchronise mouse coordinates and enable dynamic display scaling.