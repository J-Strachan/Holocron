---
isCurrent: false
needsUpdating: true
competency: ICTICT213
---
## 1. The Relationship Between Application Software, the Operating System, and Hardware

Modern computer systems operate using a layered architecture. Users do not interact directly with physical hardware components, nor do everyday applications control hardware on their own. Instead, the **Operating System (OS)** sits in the middle as an essential intermediary.

Code snippet

```mermaid
graph LR
    User["User"] <--> App["Application Software<br/>(Web Browser, Word Processor)"]
    App <--> OS["Operating System<br/>(Kernel, APIs, Device Drivers)"]
    OS <--> HW["Hardware<br/>(CPU, RAM, Wi-Fi Adapter, Storage)"]
```

### How the Layers Interact

- **Application Software:** Programs designed to perform specific tasks for the user (e.g., web browsers, spreadsheets, media players). Applications focus on user-facing features rather than hardware mechanics.
    
- **Operating System (OS):** The core system software that manages computer resources and provides common services for applications. When an application needs to perform a hardware-level action, it sends a standardized request—known as a **system call** or **Application Programming Interface (API)** request—to the OS.
    
- **Hardware:** The physical components of the computer (e.g., processor, memory, storage drives, network adapters).
    

### Real-World Example: Loading a Webpage

Applications cannot directly control physical devices safely or efficiently, as multiple programs running at once would conflict over hardware access. For example, when you open a webpage:

1. The **web browser** (application software) requests network access from the **operating system**.
    
2. The **operating system** uses a specialized piece of software called a **device driver** to translate that request into instructions the physical **Wi-Fi adapter** (hardware) understands.
    
3. The Wi-Fi adapter transmits and receives the data, passing it back up through the OS to the browser.
    

## 2. The Linux Operating System Boot Sequence

Booting is the startup process that initializes hardware and loads the operating system into memory so the computer is ready for use. In a modern Linux distribution, this process follows four distinct stages from the moment the power button is pressed to the appearance of the login screen.

Code snippet

```mermaid
flowchart LR
    A["1. UEFI / BIOS<br/>(Hardware Check & POST)"] --> B["2. GRUB2 Bootloader<br/>(OS Selection & Kernel Load)"]
    B --> C["3. Linux Kernel & initramfs<br/>(Drivers & Root Filesystem)"]
    C --> D["4. systemd (PID 1)<br/>(Services & Login Screen)"]
```

### Stage-by-Stage Breakdown

#### 1. UEFI / BIOS (Firmware Initialization)

- Pressing the power button sends electricity to the motherboard, activating built-in firmware (**UEFI** on modern systems or legacy **BIOS**).
    
- The firmware runs the **Power-On Self-Test (POST)** to verify that essential hardware—such as the CPU, RAM, and keyboard—is present and functioning properly.
    
- Once POST succeeds, the firmware checks configured storage drives to locate a bootable partition and hands control over to the bootloader.
    

#### 2. GRUB2 Bootloader

- **GRUB2** (Grand Unified Bootloader) is the standard bootloader used by most Linux distributions.
    
- If multiple operating systems or kernel versions are installed, GRUB2 displays a startup menu allowing the user to choose which one to boot.
    
- Once selected, GRUB2 locates the compressed Linux kernel image and the initial RAM disk on the storage drive and loads them into **Random Access Memory (RAM)**.
    

#### 3. Linux Kernel and `initramfs`

- The **Linux Kernel** is the core of the operating system. Once uncompressed in RAM, it takes control of the CPU, memory, and hardware interrupts.
    
- Because the kernel needs drivers to read the main storage drive where the full OS lives, it temporarily mounts **`initramfs`** (Initial RAM Filesystem) in memory.
    
- `initramfs` contains essential storage and filesystem drivers. Once the kernel uses these drivers to access the physical drive, it unmounts `initramfs` and mounts the real root filesystem (`/`).
    

#### 4. `systemd` (Process ID 1)

- With the real filesystem mounted, the kernel starts the first user-space process: **`systemd`**, which is always assigned **Process ID 1 (PID 1)**.
    
- `systemd` acts as the system and service manager. It initializes remaining hardware, mounts additional drives, starts networking, and launches essential background services (daemons) in parallel for fast startup.
    
- Finally, `systemd` starts the **Display Manager** (for a graphical desktop login) or a **getty** process (for a command-line login prompt), completing the boot sequence.