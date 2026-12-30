# Episode 1 — What is Linux? Installing Your First Machine

> Your journey from black-screen fear to server admin starts here.

## 🐧 What is Linux?

**Linux is an open-source operating system kernel.** It manages computer hardware and provides essential services that applications need to run. Operating systems built around this kernel are commonly called Linux distributions.

## Kernel vs Distro — the #1 confusion

### Kernel

The Linux kernel is the central software component responsible for managing communication between software and hardware. It acts as the resource manager of the computer.

Imagine a computer with CPU, RAM, SSD, GPU, keyboard, and network card. Applications need these resources to function — the kernel manages access to them.

**Major responsibilities of the kernel**

| Responsibility | What it does |
| -------------- | ------------ |
| Process management | Creates, schedules and terminates processes |
| Memory management | Allocates and manages RAM and virtual memory |
| Device management | Communicates with hardware through drivers |
| Filesystem management | Provides filesystem interfaces |
| Networking | Handles network protocols and sockets |
| Security | Enforces permissions and other security mechanisms |
| System calls | Provides interfaces for applications to request kernel services |

**Popular operating system kernels**

| # | Kernel | Used in / Associated operating systems |
| - | ------ | -------------------------------------- |
| 1 | **Linux** | Ubuntu, Debian, Arch, Fedora, Android |
| 2 | **Windows NT** | Windows 10, Windows 11, Windows Server |
| 3 | **XNU** | macOS, iOS, iPadOS |
| 4 | **FreeBSD** | FreeBSD |
| 5 | **OpenBSD** | OpenBSD |
| 6 | **NetBSD** | NetBSD |
| 7 | **Zircon** | Google Fuchsia |
| 8 | **QNX Neutrino** | QNX real-time operating systems |
| 9 | **seL4** | Security-focused embedded and research systems |
| 10 | **MINIX 3** | Educational and research systems |

### Distro

A Linux distribution is a complete operating system assembled around the Linux kernel. It includes the kernel plus everything needed to make the system usable:

- Linux kernel
- System libraries
- Shell and command-line utilities
- Init system and background services
- Package manager
- Software repositories
- Installation and configuration tools
- Applications
- Desktop environment (optional)

## Popular Distributions

```
Linux Distributions
|
├── Debian Family
│   ├── Debian
│   ├── Ubuntu
│   │   └── Linux Mint
│   └── Kali Linux
│
├── Red Hat Ecosystem
│   ├── Fedora
│   └── RHEL
│
└── Arch Family
    ├── Arch Linux
    ├── CachyOS
    ├── Garuda Linux
    └── EndeavourOS
```

**Package management by distro**

| Distribution | Package manager | Package format |
| ------------ | --------------- | -------------- |
| Ubuntu | APT | DEB |
| Debian | APT | DEB |
| Fedora | DNF | RPM |
| RHEL | DNF | RPM |
| Arch Linux | Pacman | PKG.TAR.ZST |

## Complete Linux system architecture

![Linux system architecture](images/linux-architecture.svg)

### Hardware

Hardware is the **physical part of a computer system** — processor, RAM, hard disk, keyboard, mouse, monitor, network card. In Linux architecture, hardware is the **foundation (bottom layer)** on which everything else operates.

### Kernel

The kernel is the core component of an operating system. It acts as the bridge between software and hardware, managing system resources and allowing applications to use hardware safely and efficiently.

### Shell

A shell is a command-line interpreter that acts as an interface between the user and the operating system. The shell is an ordinary user-space program: it reads your commands and starts programs by asking the kernel through system calls. Applications don't need to go through a shell to reach the kernel.

**Shell vs Terminal**

| Terminal | Shell |
| -------- | ----- |
| Provides a text-based interface window | Interprets and executes commands |
| Displays input and output | Processes commands |
| Runs a shell or another terminal application | Runs inside the terminal in a typical desktop setup |
| Example: Kitty, GNOME Terminal | Example: Bash, Zsh, Fish |

### Applications

Applications are the programs users interact with to perform tasks. They run primarily in user space and use OS services through libraries, system calls and other interfaces.

Examples: Firefox (browsing), VLC (media), Kitty (terminal), Kdenlive (video editing), Python (programming), VirtualBox/QEMU (virtualization).

A complete Linux distribution also includes: bootloader, init system, package manager, system utilities, desktop environment (optional), applications, configuration files.

## User Space vs Kernel Space

One of the most important concepts in Linux architecture:

- **Kernel Space:** Where the kernel executes and manages hardware and system resources.
- **User Space:** Where regular applications and user programs execute.

**Why the separation?** Applications should not have unrestricted access to hardware or critical kernel memory.

- Firefox runs in user space.
- VLC runs in user space.
- The Linux kernel runs in kernel space.

This separation improves **security, stability, and resource management**.

![How reading a file crosses from user space to kernel space](images/user-vs-kernel-space.svg)

## System Calls

A system call is a mechanism through which a user-space program requests a service from the kernel.

| System call | Purpose |
| ----------- | ------- |
| `open()` | Open a file |
| `read()` | Read data |
| `write()` | Write data |
| `fork()` | Create a process |
| `execve()` | Execute a program |

**Example:** When an application wants to read a file, it requests the kernel through a system call rather than accessing the storage hardware directly.

## System Libraries

System libraries are collections of pre-written code that provide reusable functions for applications — reading/writing files, allocating memory, creating processes, network operations — so apps don't implement everything from scratch.

**Example: GNU C Library (glibc)** — one of the most widely used system libraries in Linux distributions.

## What Happens When Linux Boots?

1. **BIOS / UEFI** — Initializes hardware and finds a bootable device.
2. **Bootloader (GRUB)** — Loads the Linux kernel and the initramfs.
3. **Linux Kernel** — Initializes hardware and essential system components.
4. **initramfs** — A temporary filesystem in RAM with the tools and drivers needed to mount your real root filesystem.
5. **Init System (systemd)** — Starts services and brings the system to its configured state.
6. **Login Screen / Terminal** — The user can now log in and use the system.

---

## Install Demo — VirtualBox + Ubuntu on Windows

### Before you start — check virtualization

On Windows, open **Task Manager → Performance → CPU** and look for **Virtualization: Enabled**. If it says Disabled, turn on **Intel VT-x** or **AMD-V (SVM)** in your BIOS/UEFI settings.

### Part 1 — Download the required software

**1. Oracle VirtualBox** → [Download for Windows hosts](https://www.virtualbox.org/wiki/Downloads)

**2. Ubuntu 26.04 LTS Desktop** → [Download the 64-bit ISO](https://ubuntu.com/download/desktop)

### Part 2 — Install VirtualBox on Windows

1. Open the VirtualBox installer → click **Next**
2. Keep default installation components and directory
3. Click **Install** (Windows may briefly disconnect the network — this is normal)
4. Approve driver installation prompts
5. Finish; restart Windows if requested

> You don't need the Extension Pack for a basic Ubuntu VM. USB 2.0/3.0 controllers are built in since VirtualBox 7.0.

### Part 3 — Create the Ubuntu virtual machine

Open VirtualBox → **New**:

**VM Name:** Ubuntu 26.04 LTS  |  **Type:** Linux  |  **Version:** Ubuntu (64-bit)

| Hardware | Recommended |
| -------- | ----------- |
| RAM | 6 GB |
| CPU | 4 cores |
| Video memory | 128 MB |
| Graphics controller | VMSVGA |
| 3D acceleration | Enabled |

| Virtual hard disk | Recommended |
| ----------------- | ----------- |
| Disk format | VDI |
| Allocation | Dynamically allocated |
| Disk size | 50 GB |
| EFI | Enabled |

> Ubuntu 26.04 asks for 6 GB of RAM. On an 8 GB PC, try 4 GB (expect it to be slower) or use a lighter flavour such as Lubuntu. Give the VM no more than half your CPU cores.

### Part 4 — Configure VM settings before booting

Select the VM → **Settings**:

- **System → Motherboard:** Enable EFI; boot order: Optical, Hard Disk
- **System → Processor:** 4 CPUs; enable PAE/NX
- **Display → Screen:** Video Memory 128 MB; Graphics Controller VMSVGA; enable 3D Acceleration
- **Storage:** Select the optical drive → attach your Ubuntu ISO
- **Network:** Adapter 1 enabled; Attached to: NAT

Click OK, then start the VM and install Ubuntu. If the screen is black or glitchy, turn off 3D Acceleration.

---

## Bonus: Install KVM on Linux instead

<details>
<summary><b>Arch Linux</b></summary>

```bash
# Step 1: Update and install packages
sudo pacman -Syu
sudo pacman -S --needed   qemu-desktop libvirt virt-manager virt-viewer   dnsmasq iptables edk2-ovmf

# Step 2: Enable modular libvirt daemons (clean setup)
sudo systemctl disable --now libvirtd.service
sudo systemctl enable --now   virtqemud.socket   virtnetworkd.socket   virtstoraged.socket

# Step 3: Start the default NAT network
sudo virsh net-autostart default
sudo virsh net-start default   # "already active" is fine

# Step 4: Add your user to the groups
sudo usermod -aG libvirt,kvm $USER

# Step 5: Reboot
sudo reboot
```
</details>

<details>
<summary><b>Ubuntu / Debian</b></summary>

```bash
# Step 1: Update packages
sudo apt update && sudo apt upgrade -y

# Step 2: Install everything
sudo apt install -y   qemu-system-x86 qemu-utils libvirt-daemon-system libvirt-clients   virt-manager virt-viewer dnsmasq-base bridge-utils ovmf cpu-checker

# Step 3: Check hardware virtualization
kvm-ok

# Step 4: Enable libvirt
sudo systemctl enable --now libvirtd.service

# Step 5: Add your user to the required groups
sudo usermod -aG libvirt,kvm $USER

# Step 6: Enable default virtual networking
sudo virsh net-autostart default
sudo virsh net-start default   # "already active" is fine

# Step 7: Reboot
sudo reboot
```
</details>

<details>
<summary><b>Fedora</b></summary>

```bash
# Step 1: Update
sudo dnf upgrade --refresh -y

# Step 2: Install virtualization group (QEMU, KVM, libvirt, virt-manager)
sudo dnf install -y @virtualization

# Step 3: Enable modular libvirt daemons
sudo systemctl enable --now virtqemud.socket
sudo systemctl enable --now virtnetworkd.socket
sudo systemctl enable --now virtstoraged.socket

# Step 4: Add your user to groups
sudo usermod -aG libvirt,kvm $USER

# Step 5: Start default NAT networking
sudo virsh net-autostart default
sudo virsh net-start default   # "already active" is fine

# Step 6: Reboot
sudo reboot
```
</details>

---

## 🎯 YOUR MISSION

1. Install Ubuntu in a VM exactly as shown
2. Open the terminal and run:

```bash
echo "I am $(whoami) and I run $(uname -s)"
```

3. Screenshot it → drop it in the comments ✅

## NEXT EPISODE

**Terminal Survival: The 15 Commands You'll Use Every Day**

Subscribe so you don't miss Episode 2.
