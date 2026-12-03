---
isCurrent: true
needsUpdating: true
competency: ICTICT213
---
# Installing `Pop!_OS` in a Virtual Machine (`KVM`) on `Ubuntu`

## Part 1: Step-by-Step Installation Guide

This guide walks through installing `Pop!_OS` (Intel/AMD LTS edition) inside `KVM`/`QEMU` using Virtual Machine Manager (`virt-manager`) on an `Ubuntu` host machine.

### Prerequisites

![[KVM Shared Setup#Host Prerequisites]]

---

### Step 1: Verify Virtualisation Support and Install `KVM` on the `Ubuntu` Host

![[KVM Shared Setup#Step 1: Verify Virtualisation Support and Install `KVM` on the `Ubuntu` Host]]

---

### Step 2: Download the `Pop!_OS` Intel/AMD LTS ISO

1. Open your browser and visit System76's official `Pop!_OS` download page (`https://system76.com/download-pop/`).
![[vmISODownloadPopOS.png]]
2. Download the standard **Pop!_OS LTS** (`x86_64` Intel/AMD) `.iso` image. *(Do not choose the NVIDIA ISO, as the virtual machine uses a virtualised `Virtio` display adapter rather than a physical NVIDIA GPU.)*

![[vmPopOSDownloaded.png]]

---

### Step 3: Create and Configure the Virtual Machine (with UEFI)

![[KVM Shared Setup#Launch Virt-Manager and Select Local Media]]

4. Click **Browse...** -> **Browse Local**, select your `pop-os` `.iso` file, and allow `virt-manager` to grant search permissions if prompted.
5. Uncheck **Automatically detect from the installation media/source**, type **Ubuntu** in the OS search field, and select **Ubuntu 24.04 LTS** (or the closest available `Ubuntu` LTS entry). Click **Forward**.
6. Allocate hardware resources and click **Forward**:
   * **Memory:** `4096` MiB (4 GB) minimum; `8192` MiB (8 GB) recommended.
   * **CPUs:** `2` or `4` cores.
7. Select **Create a disk image for the virtual machine**, set the storage capacity to **25.0 GiB** (or **30.0 GiB**), and click **Forward**.
8. On the final summary screen, name the VM `Pop-OS`, check **Customize configuration before install**, and click **Finish**:
   * **Enable UEFI Firmware (Required for `Pop!_OS`):** In the **Overview** tab, change **Firmware** from `BIOS` to **`UEFI x86_64: /usr/share/OVMF/OVMF_CODE_4M.fd`** (or `OVMF_CODE.fd` without Secure Boot).
   * **Configure Graphics:** In the **Video** tab, set **Model** to **Virtio**.
   * Click **Apply**, then click **Begin Installation** in the top-left corner.

![[vmConfigureUEFI.png]]

---

### Step 4: Install `Pop!_OS` onto the Virtual Disk

1. When the VM boots past the TianoCore UEFI splash screen, allow it to load into the live `Pop!_OS` environment and launch the **Install Pop!_OS** wizard.

![[vmPopOSInstalling.png]]

2. Step through the graphical installer:
   * **Language & Keyboard:** Select your language, country, and keyboard layout (such as `English (US)`).
   * **Installation Type:** Select **Clean Install**.
   * **Select Drive:** Choose the virtual `VirtIO Block Device` (`/dev/vda`) and click **Erase and Install**.
   * **User Account & Encryption:** Create your user account and password. On the drive encryption screen, choose **Don't Encrypt** for better virtual disk performance.
   ![[vmPopDontEncrypt.png]]

![[vmPopOSInstallCopying.png]]

3. Wait for the installation to complete, then click **Restart Device**.
4. **Eject the installation ISO:**

![[KVM Shared Setup#Eject the Installation ISO]]

---

### Step 5: Complete First-Boot Setup and Install Guest Agents

1. On first boot into your installed `Pop!_OS` system, log in and complete the initial desktop setup wizard (`COSMIC` / `GNOME` welcome steps).

![[vmPopOSInstallComplete.png]]

2. **Install Guest Agents:**

![[KVM Shared Setup#Install Guest Agents for Display Scaling and Clipboard Sharing]]

![[vmPopResize.gif]]

---

## Part 2: Technical Theory — How `KVM` Runs `Pop!_OS`

`Pop!_OS` is derived from `Ubuntu` (`x86_64`), meaning it shares the exact same CPU instruction set architecture as your `Ubuntu` host. However, `Pop!_OS` uses a modern UEFI bootloader architecture (`systemd-boot` and `kernelstub`) rather than legacy BIOS/GRUB, which shapes how the virtual machine must be configured.

### 1. Native `x86_64` Execution via `KVM`

Because both your `Ubuntu` host and the `Pop!_OS` guest run on the **`x86_64`** architecture, `KVM` does not need to translate CPU instructions.

```mermaid
flowchart TD
    A["Pop!_OS Guest (COSMIC Desktop & Linux Kernel)"] --> B["OVMF UEFI Firmware + Virtual Hardware (vCPU, VirtIO Disk, Virtio GPU)"]
    B --> C["QEMU User-Space Emulator (Peripherals & SPICE Display)"]
    C <--> D["Ubuntu Linux Kernel + KVM Module (kvm.ko / kvm_intel / kvm_amd)"]
    D --> E["Physical Hardware (x86_64 CPU with VT-x/AMD-V, RAM, NVMe SSD)"]
```

* **Near-Native CPU Speed:** `KVM` maps virtual CPU threads (`vCPU`) directly onto physical processor cores using **Intel VT-x** or **AMD-V**, isolating guest memory through kernel page tables (EPT/NPT).
* **Paravirtualised `VirtIO` Devices:** Rather than emulating slow legacy IDE drives or older network cards, `QEMU` exposes paravirtualised `VirtIO` storage (`/dev/vda`) and network (`NIC`) interfaces that communicate directly with `Pop!_OS`'s built-in Linux `virtio` kernel drivers.

### 2. UEFI Firmware (`OVMF`) and `systemd-boot` Isolation

Unlike standard `Ubuntu` installations that support legacy BIOS booting with GRUB, `Pop!_OS` defaults to **UEFI** booting managed by **`systemd-boot`** and **`kernelstub`**.

> [!note] Why `OVMF` Firmware Is Essential
> Selecting **UEFI x86_64 (`OVMF`)** in `virt-manager` provides a virtualised UEFI environment inside the `.qcow2` disk. Without UEFI enabled, `Pop!_OS` either fails to boot after installation or leaves the virtual disk unbootable.

* **Complete Bootloader Isolation:** When `Pop!_OS` creates its 1 GiB FAT32 EFI System Partition (`/boot/efi`) and root partition (`/`) inside `Pop-OS.qcow2`, those partitions exist solely inside a single file on your `Ubuntu` filesystem. Updating the kernel or bootloader inside `Pop!_OS` cannot affect your host `Ubuntu` system's bootloader.

### 3. Graphics Acceleration (`Virtio` + `SPICE`)

`Pop!_OS`'s desktop compositor (`COSMIC` / Wayland) relies on hardware-accelerated rendering. Configuring the VM with the **`Virtio`** display adapter and installing **`spice-vdagent`** inside `Pop!_OS` provides a paravirtualised graphics pipeline (`VirGL`) and dynamic display protocol, preventing sluggish frame rates and enabling automatic window resizing and clipboard synchronisation.