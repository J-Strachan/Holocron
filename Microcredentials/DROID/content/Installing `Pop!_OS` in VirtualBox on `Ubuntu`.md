---
isCurrent: true
needsUpdating: true
---

# Installing `Pop!_OS` in VirtualBox on `Ubuntu`

This guide walks you through installing `Pop!_OS` (System76's `Ubuntu`-based Linux distribution) inside Oracle VirtualBox on an `Ubuntu` host machine, followed by an explanation of the virtualisation, graphics acceleration, and boot architecture concepts behind the setup.

---

## Part 1: Step-by-Step Installation Guide

### Prerequisites
Before starting, ensure you have:
* An `Ubuntu` host machine (`x86_64` CPU) with at least **8 GB RAM** (16 GB recommended) and **35 GB free disk space**.
* Hardware virtualisation enabled in your computer's UEFI/BIOS (`Intel VT-x` or `AMD-V`).
* Administrative (`sudo`) privileges on your `Ubuntu` host.

---

### Step 1: Install VirtualBox on the `Ubuntu` Host
*(If VirtualBox is already installed on your `Ubuntu` host, skip to Step 2.)*

1. Open the `Ubuntu` Terminal by pressing `Ctrl` + `Alt` + `T`, then update your package list and install VirtualBox along with its Extension Pack:
   ```bash
   sudo apt update && sudo apt install -y virtualbox virtualbox-ext-pack
   ```

   > [!note] Extension Pack Licence Prompt
   > During installation, a prompt will appear in your terminal asking you to accept the VirtualBox PUEL licence for the Extension Pack. Press `Tab` to highlight `<Ok>`, press `Enter`, then select `<Yes>`.

2. Add your `Ubuntu` user account to the `vboxusers` group so your virtual machine can access USB peripherals if needed later:
   ```bash
   sudo usermod -aG vboxusers $USER
   ```

   > [!example] Screenshot Placeholder 1
   > `Ubuntu` Terminal window showing the completed `virtualbox` installation and `virtualbox --help | head -n 1` version verification output.

   *Verification:* Run `virtualbox --help | head -n 1` to confirm VirtualBox is installed, then **log out and log back in** to your `Ubuntu` session so your new `vboxusers` group membership takes effect.

---

### Step 2: Download the `Pop!_OS` ISO Image
`Pop!_OS` provides two main ISO variants: an **Intel/AMD** edition and an **NVIDIA** edition. Because VirtualBox presents a virtualised graphics adapter rather than passing through a physical NVIDIA GPU directly, you must download the standard **Intel/AMD** ISO.

1. Open your web browser and go to the official System76 `Pop!_OS` download page: [https://pop.system76.com](https://pop.system76.com)
2. Click **Download** and select the standard **LTS (Intel/AMD)** `.iso` release (for example, `pop-os_22.04_amd64_intel_42.iso`).

![[vmISODownloadPopOS.png]]

   *Verification:* Open your `~/Downloads` folder (or run `ls -lh ~/Downloads` in the terminal) and confirm the `.iso` file has finished downloading completely (typically around 2.5–3 GB).

---

### Step 3: Create and Configure Your Virtual Machine
1. Open the `Ubuntu` Activities overview (press the `Super` key), type `VirtualBox`, and press `Enter` to launch **Oracle VM VirtualBox**.
2. Click **New** (`Ctrl` + `N`) and configure the initial settings:
   * **Name:** `Pop!_OS`
   * **ISO Image:** Browse to `~/Downloads` and select the `Pop!_OS` `.iso` file you downloaded in Step 2.
   * **Type:** `Linux`
   * **Version:** Select **Ubuntu (64-bit)** (`Pop!_OS` is built directly on `Ubuntu`'s 64-bit architecture).
   * Tick **Skip Unattended Installation** so you can complete the `Pop!_OS` graphical installer manually.

   > [!example] Screenshot Placeholder 3
   > VirtualBox "Create Virtual Machine" window showing Name set to `Pop!_OS`, ISO Image selected, Type set to `Linux`, Version set to `Ubuntu (64-bit)`, and `Skip Unattended Installation` ticked.

3. Click **Next** to allocate virtual hardware resources:
   * **Base Memory (RAM):** Set to `4096 MB` (4 GB) recommended (`2048 MB` absolute minimum).
   * **Processors:** `2 CPUs` (or `4 CPUs` if your host has 8 or more threads).
4. Click **Next** to create a virtual hard drive:
   * Select **Create a Virtual Hard Disk Now** and set the size to **25.00 GB** or **30.00 GB** (dynamically allocated).
5. Click **Finish**, then select your new VM in the left sidebar and click **Settings** (`Ctrl` + `S`):
   * Go to **System** $\rightarrow$ **Motherboard** and ensure **Enable EFI (special OSes only)** is ticked if you want to mirror `Pop!_OS`'s native UEFI `systemd-boot` layout (leaving it unticked uses legacy BIOS/GRUB, which also works in VirtualBox).
   * Go to **Display** $\rightarrow$ **Screen**, increase **Video Memory** to **128 MB**, and ensure **Graphics Controller** is set to **VMSVGA**.
   * Go to **Network** $\rightarrow$ **Adapter 1** and confirm it is attached to **NAT**.
   * Click **OK**.

   > [!example] Screenshot Placeholder 4
   > VirtualBox VM Settings $\rightarrow$ Display $\rightarrow$ Screen tab showing Video Memory set to `128 MB` and Graphics Controller set to `VMSVGA`.

   *Verification:* Confirm the VirtualBox summary pane shows `Ubuntu (64-bit)`, `4096 MB` RAM, `128 MB` Video Memory, and your `Pop!_OS` `.iso` attached to the Optical Drive.

---

### Step 4: Install `Pop!_OS` onto the Virtual Disk
1. Select your `Pop!_OS` VM and click **Start**.
2. Wait for the `Pop!_OS` live environment to boot and launch the **Install Pop!_OS** wizard automatically.

   > [!example] Screenshot Placeholder 5
   > `Pop!_OS` live desktop inside VirtualBox displaying the initial "Select Language" installer screen.

3. Step through the graphical installer prompts:
   * **Select Language & Keyboard Layout:** Choose your language and keyboard layout (e.g., `English` and `English (UK)` or `Australian`).
   * **Install Type:** Select **Clean Install** (this safely formats only your virtual 25–30 GB `.vdi` disk, not your `Ubuntu` host drive).
   * **Select a Drive:** Click on the `VBOX HARDDISK` (`25.0 GB` / `30.0 GB`) and click **Erase and Install**.
   * **Create User Account:** Enter your Full Name, Username, and a strong Password.
   * **Drive Encryption:** Choose **Don't Encrypt** for faster VM performance (or set an encryption password if testing LUKS encryption).

   > [!example] Screenshot Placeholder 6
   > `Pop!_OS` installer "Select a Drive" screen showing `VBOX HARDDISK` selected prior to clicking `Erase and Install`.

4. Wait for the file copy and bootloader configuration to finish, then click **Restart Device**.
   * *Verification:* When prompted to remove the installation medium, press `Enter` (or power off the VM, go to **Settings** $\rightarrow$ **Storage**, verify the `.iso` is removed from the optical drive, and start the VM).

   > [!example] Screenshot Placeholder 7
   > VirtualBox Settings $\rightarrow$ Storage tab showing the `Pop!_OS` `.iso` ejected from the virtual optical drive.

---

### Step 5: Complete First-Boot Setup and Install Guest Additions
1. Log into your new `Pop!_OS` installation and step through the **Welcome** setup wizard (configure Dock behaviour, Top Bar icons, Wi-Fi/Network, Timezone, and Online Accounts).

   > [!example] Screenshot Placeholder 8
   > `Pop!_OS` COSMIC desktop environment showing the initial user desktop after first login.

2. To enable dynamic window resizing, shared clipboard, and seamless mouse pointer integration, open the Terminal inside `Pop!_OS` (`Super` + `T`) and install the **VirtualBox Guest Additions** packages:
   ```bash
   sudo apt update
   sudo apt install -y build-essential dkms linux-headers-$(uname -r) virtualbox-guest-utils virtualbox-guest-x11
   sudo reboot
   ```

   > [!example] Screenshot Placeholder 9
   > Resized VirtualBox window on `Ubuntu` showing the `Pop!_OS` desktop scaling dynamically to fit the window resolution.

   *Verification:* After `Pop!_OS` reboots, resize the VirtualBox window or press `Right Ctrl` + `F` to enter fullscreen mode; the desktop resolution should automatically adjust to match the window dimensions.

---

## Part 2: Technical Theory — How Virtualisation Works Under the Hood

Running `Pop!_OS` inside an `Ubuntu` host demonstrates how two `Debian`/`Ubuntu`-derived Linux distributions interact across a **Type-2 hypervisor**, virtualised graphics pipelines, and independent bootloaders.

### 1. Type-2 Hypervisor Architecture on `Ubuntu`
VirtualBox acts as a **Type-2 (hosted) hypervisor** running in user space on top of your `Ubuntu` host kernel, while presenting emulated and paravirtualised hardware to the guest `Pop!_OS` kernel.

```mermaid
flowchart TD
    Guest["Pop!_OS (Guest OS, COSMIC Desktop & Apps)"]
    VHW["Virtual Hardware (VMSVGA GPU, VDI Disk, NAT NIC)"]
    VBox["Oracle VirtualBox (Type-2 Hypervisor)"]
    Host["Ubuntu Linux (Host OS & Linux Kernel)"]
    PHW["Physical Hardware (x86_64 CPU, RAM, NVMe SSD)"]

    Guest --> VHW
    VHW --> VBox
    VBox --> Host
    Host --> PHW
```

Because both `Ubuntu` (host) and `Pop!_OS` (guest) target the **`x86_64` (AMD64)** instruction set architecture, VirtualBox does not need to translate CPU instructions. Instead, it uses hardware-assisted virtualisation (`Intel VT-x` or `AMD-V`) to run guest user-space applications directly on your physical CPU cores while intercepting privileged kernel calls to keep the host and guest isolated.

### 2. Why Use the Intel/AMD ISO Instead of the NVIDIA ISO?
System76 distributes an NVIDIA-specific ISO that bundles proprietary NVIDIA GPU drivers (`nvidia-driver-*`) pre-configured for bare-metal laptops and desktops.
* Inside a VirtualBox VM, the guest operating system does **not** have direct PCIe access to your host's physical graphics card unless PCIe passthrough (VFIO) is configured on a Type-1 hypervisor.
* Instead, VirtualBox exposes a virtual graphics device (**VMSVGA**). Using the standard **Intel/AMD** ISO avoids unnecessary proprietary NVIDIA kernel modules and relies on open-source Mesa/Gallium3D drivers that pair cleanly with VirtualBox's VMSVGA display controller.

### 3. Bootloader & Storage Isolation (`GRUB` vs. `systemd-boot`)
* **Host vs. Guest Bootloaders:** Your `Ubuntu` host boots from your physical SSD using **GRUB2**, whereas `Pop!_OS` natively uses **`systemd-boot`** (managed via `kernelstub`) when installed in UEFI mode, or GRUB in legacy BIOS mode. Because VirtualBox isolates the guest inside its own virtual block device (`/dev/sda` backed by a `.vdi` file on `Ubuntu`), `Pop!_OS` writes its EFI System Partition (ESP) and bootloader exclusively inside that virtual disk without modifying your `Ubuntu` host's boot partition.
* **Dynamic VDI Allocation:** The 25–30 GB `.vdi` file stored in `~/VirtualBox VMs/Pop!_OS/` grows dynamically as `Pop!_OS` writes system files and updates, conserving host disk space while appearing to the guest OS as a full-capacity physical drive.
* **NAT Networking & Guest Additions:** VirtualBox's **NAT** engine translates guest network traffic through `Ubuntu`'s active network interface (`eth0` or `wlan0`), while **`virtualbox-guest-x11`** loads DKMS kernel modules into `Pop!_OS`'s newer Linux kernel to synchronise X11 display resizing and host-guest clipboard sharing.