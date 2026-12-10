---
competency: ICTICT213
isCurrent: true
needsUpdating: true
---

# `KVM` Shared Setup Components on `Ubuntu`

This reference note contains reusable setup steps for running virtual machines in `KVM`/`QEMU` (`virt-manager`) on an `Ubuntu` host, designed to be embedded into individual OS installation guides using Obsidian transclusions (`![[kvm_shared_setup#Heading]]`).

---

## Host Prerequisites

* An `Ubuntu` host machine (`x86_64` CPU) with at least **8 GB RAM** and **30 GB free disk space**.
* Hardware virtualisation enabled in your host's UEFI/BIOS (Intel VT-x or AMD-V).
* Administrative (`sudo`) access on the `Ubuntu` host.

---

## Step 1: Verify Virtualisation Support and Install `KVM` on the `Ubuntu` Host

1. Open a terminal (`Ctrl + Alt + T`) and check that your processor supports hardware virtualisation:
   ```bash
   egrep -c '(vmx|svm)' /proc/cpuinfo
   ```
   *(Ensure the output is greater than `0`.)*
2. Update your package index and install `QEMU`/`KVM`, `libvirt`, Virtual Machine Manager (`virt-manager`), and `ovmf` (UEFI firmware support):
   ```bash
   sudo apt update
   ```
   You may need to authenticate with your password. Enter it, press enter and wait for the process to finish.
   ```bash
   sudo apt install -y qemu-system-x86 libvirt-daemon-system libvirt-clients bridge-utils virt-manager ovmf
   ```
3. Add your `Ubuntu` user account to the `libvirt` and `kvm` groups so you can manage virtual machines without `sudo`, then start and enable the `libvirtd` service:
   ```bash
   sudo usermod -aG libvirt,kvm $USER
   ```
   Press enter, and then enter.
   ```bash
   sudo systemctl enable --now libvirtd
   ```
4. **Restart your device completely and log back in** so your updated group permissions take effect.

![[vmInstallConfirmed.png]]

---

## Launch Virt-Manager and Select Local Media

1. Launch **Virtual Machine Manager** (`virt-manager`) from your `Ubuntu` application menu.
2. Confirm **QEMU/KVM** is connected. *(If it says "Not Connected" or "No active connection", click **File** -> **Add Connection...**, select **QEMU/KVM**, and click **Connect**.)*
3. Click the **Create a new virtual machine** icon (top-left monitor icon), select **Local install media (ISO image or CDROM)**, and click **Forward**.

![[vmCreateNew.png]]

---

## Eject the Installation ISO

If the VM boots back into the live installer instead of your installed system:

1. Click **Virtual Machine** -> **Shut Down** -> **Force Off**.
2. Click the **Show virtual hardware details** (lightbulb) icon in the VM toolbar.
3. Select **SATA CDROM 1** in the left sidebar, click **Disconnect**, and power the VM back on.


---

## Install Guest Agents for Display Scaling and Clipboard Sharing

To enable dynamic window resizing, seamless mouse integration, and bidirectional clipboard sharing between `Ubuntu` and your guest OS, open the terminal inside the VM and install the `QEMU` and `SPICE` guest agents:

```bash
sudo apt update
```
Once completed, enter the following command:
```bash
sudo apt install -y qemu-guest-agent spice-vdagent
```
Once completed, enter the following command:
```bash
sudo reboot
```