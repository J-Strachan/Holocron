---
isCurrent: true
needsUpdating: true
---
# Installing `Raspberry Pi OS` in a Virtual Machine (`KVM`) on `Ubuntu`

## Part 1: Step-by-Step Installation Guide

This guide walks through installing `Raspberry Pi Desktop` (the 64-bit `amd64` edition for PCs) inside `KVM`/`QEMU` using `virt-manager` on an `Ubuntu` host machine.

### Prerequisites

![[KVM Shared Setup#Host Prerequisites]]

---

### Step 1: Verify Virtualisation Support and Install `KVM` on the `Ubuntu` Host

![[KVM Shared Setup#Step 1: Verify Virtualisation Support and Install `KVM` on the `Ubuntu` Host]]

---

### Step 2: Download the `x86_64` `Raspberry Pi Desktop` ISO

Standard `Raspberry Pi OS` images are compiled for ARM processors and will not boot natively in `KVM` on an `x86_64` computer. You must download the PC/Mac `x86_64` ISO image.

1. Open your browser and navigate to the official Raspberry Pi operating system downloads page (`https://www.raspberrypi.com/software/operating-systems/`).
2. Scroll to **Raspberry Pi Desktop** (the `Debian`-based `amd64` edition for PC and Mac) and download the `.iso` file.

> [!example] Screenshot 2
> Capture your browser download bar or `~/Downloads` folder in the file manager showing the completed `Raspberry Pi Desktop` `.iso` file.

---

### Step 3: Create and Configure the Virtual Machine

![[KVM Shared Setup#Launch Virt-Manager and Select Local Media]]

4. Click **Browse...** -> **Browse Local**, select your `Raspberry Pi Desktop` `.iso` file, and allow `virt-manager` to grant search permissions if prompted.
5. Uncheck **Automatically detect from the installation media/source**, type **Debian** in the OS search box, and select **Debian 13 (Trixie)** (or **Debian 12 (Bookworm)**). Click **Forward**.
6. Assign hardware resources and click **Forward**:
   * **Memory:** `2048` MiB (2 GB) minimum; `4096` MiB (4 GB) recommended.
   * **CPUs:** `2` cores.
7. Select **Create a disk image for the virtual machine**, set the size to **20.0 GiB**, and click **Forward**.
8. On the final screen, name the VM `Raspberry-Pi-OS`, verify **Network selection** is set to **Virtual network 'default': NAT**, check **Customize configuration before install**, and click **Finish**:
   * Select **Video** in the left sidebar and set **Model** to **Virtio**.
   * Click **Apply**, then click **Begin Installation** in the top-left corner.

> [!example] Screenshot 4
> Capture the `virt-manager` hardware configuration window showing the `Virtio` video model, `20 GiB` storage, and `NAT` network adapter before starting the installation.

---

### Step 4: Install `Raspberry Pi Desktop` onto the Virtual Disk

1. When the VM boots from the ISO, use the arrow keys at the boot menu to select **Graphical install** (or boot the live desktop and launch **Install Raspberry Pi OS** from **System Tools**) and press `Enter`.

> [!example] Screenshot 5
> Capture the initial `Raspberry Pi Desktop` boot menu or live desktop installer prompt inside the VM window.

2. Follow the on-screen installer prompts:
   * **Language & Keyboard:** Choose your preferred locale (such as `English` and `British English`).
   * **Partitioning:** Choose **Guided - use entire disk** (or **Erase disk** in the Calamares installer), select the virtual `vda` disk (`VirtIO Block Device`), and write changes to disk.
   * **Bootloader:** Confirm installing the bootloader to the primary virtual drive (`/dev/vda`) if prompted.

> [!example] Screenshot 6
> Capture the disk partitioning confirmation step showing the virtual `vda` drive selected.

3. When the installation completes, restart the virtual machine.
4. **Eject the installation ISO:**

![[KVM Shared Setup#Eject the Installation ISO]]

---

### Step 5: Complete First-Boot Setup and Install Guest Tools

1. On first boot into the installed desktop, step through the **Welcome to Raspberry Pi** setup wizard to configure your country, keyboard layout, user account, and system updates.

> [!example] Screenshot 8
> Capture the `Raspberry Pi Desktop` environment after completing the first-boot setup wizard.

2. **Install Guest Agents:**

![[KVM Shared Setup#Install Guest Agents for Display Scaling and Clipboard Sharing]]

> [!example] Screenshot 9
> Capture the `Raspberry Pi Desktop` window resized cleanly to a custom dimension alongside the terminal showing `qemu-guest-agent` and `spice-vdagent` installed.

---

## Part 2: Technical Theory — How `KVM` Runs `Raspberry Pi Desktop`

Running `Raspberry Pi OS` on an `Ubuntu` computer involves crossing two distinct technical boundaries: **Type-1 kernel-level virtualisation** and **CPU instruction set architecture (ISA)**.

### 1. Type-1 Hypervisor Architecture (`KVM` + `QEMU` + `libvirt`)

Unlike Type-2 hypervisors (such as VirtualBox) that run as user-space applications on top of the host operating system, `KVM` (Kernel-based Virtual Machine) turns the `Ubuntu` Linux kernel itself into a **Type-1 (bare-metal) hypervisor**.

```mermaid
flowchart TD
    A["Raspberry Pi Desktop (Guest OS & Applications)"] --> B["Virtual Hardware (vCPU, VirtIO Disk, NAT NIC, SPICE Display)"]
    B --> C["QEMU User-Space Emulator (Peripherals & I/O)"]
    C <--> D["Ubuntu Linux Kernel + KVM Module (kvm.ko / kvm_intel / kvm_amd)"]
    D --> E["Physical Hardware (x86_64 CPU with VT-x/AMD-V, RAM, NVMe SSD)"]
```

* **`KVM` (`kvm.ko`):** Uses hardware-assisted virtualisation extensions (**Intel VT-x** or **AMD-V**) to run guest `x86_64` CPU instructions directly on your physical processor cores at near-native speed.
* **`QEMU`:** Emulates virtual peripherals—such as `VirtIO` storage controllers, network cards, USB hubs, and `Virtio` graphics—for the guest OS.
* **`libvirt` & `virt-manager`:** `libvirtd` manages VM lifecycles and virtual networking in the background, while `virt-manager` provides the graphical console.

### 2. Instruction Set Architecture (`ARM64` vs. `x86_64`)

Physical Raspberry Pi boards (Pi 3, 4, and 5) use **ARM** processors (`aarch64`), which rely on a Reduced Instruction Set Computing (RISC) design. Most desktop and laptop computers running `Ubuntu` use **`x86_64`** processors (Intel or AMD), which use a Complex Instruction Set Computing (CISC) design.

> [!note] Why Standard Raspberry Pi Images Fail in Hardware Virtualisation
> `KVM` passes `x86_64` machine code directly to your host CPU rather than translating foreign CPU instructions. Booting a standard `ARM64` `Raspberry Pi OS` image in a standard `x86_64` `KVM` virtual machine fails immediately because your physical CPU cannot natively decode ARM instructions.

`Raspberry Pi Desktop` solves this by packaging the official Raspberry Pi desktop environment and utilities on top of standard 64-bit `Debian` (`amd64`), allowing `KVM` to execute it natively without slow full-CPU emulation.

### 3. Virtual Storage, Networking, and Paravirtualised Drivers

* **`.qcow2` (QEMU Copy-On-Write) Disk Image:** The 20 GiB virtual disk appears inside the guest as a high-speed paravirtualised block device (`/dev/vda`). Thin provisioning ensures the `.qcow2` file on your `Ubuntu` SSD only consumes space as files are written inside the VM.
* **Virtual `default` NAT Network:** `libvirt` creates a virtual bridge (`virbr0`) that acts as a NAT router. Outbound network traffic from `Raspberry Pi Desktop` is translated through your `Ubuntu` host's IP address, providing immediate internet access without requiring a separate IP lease on your local network.
* **Guest Agents (`spice-vdagent` & `qemu-guest-agent`):** Installing `spice-vdagent` enables seamless mouse pointer integration, bidirectional clipboard sharing, and automatic display resolution scaling whenever you resize the `virt-manager` window.