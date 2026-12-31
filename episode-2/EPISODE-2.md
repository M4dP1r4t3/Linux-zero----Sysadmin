# Episode 2 - Linux Filesystem Explained

# 🐧 Understanding the Linux Filesystem

**A Linux filesystem hierarchy is the organized directory structure used by Linux to store and access system files, applications, configuration files, logs, user data and other resources.**

Before learning Linux commands, it is important to understand where everything is stored.

As a Linux administrator, you'll regularly work with configuration files, application directories, system logs, user directories and device information.

Understanding the filesystem hierarchy helps you know where to find them.

# What is a Filesystem?

A filesystem is a method used by an operating system to organize, store, manage and retrieve data on a storage device.

Whenever you save a document, install software, download a video or create a directory, the operating system needs a way to organize that information.

That's the job of a filesystem.

**Popular Filesystem Types**

|Filesystem|Commonly used in|
|---|---|
|ext4|Linux|
|XFS|Linux servers|
|Btrfs|Linux|
|ZFS|Linux and other Unix-like systems|
|FAT32|USB drives and removable storage|
|NTFS|Windows|

These are different filesystem formats.

But there is another concept we need to understand.

**Filesystem vs Filesystem Hierarchy**

|Filesystem|Filesystem Hierarchy|
|---|---|
|Defines how data is stored and organized on storage media.|Defines how files and directories are organized and accessed.|
|Example: ext4, XFS, Btrfs.|Example: `/home`, `/etc`, `/var`, `/usr`.|
|Deals with storing and retrieving data.|Deals with organizing system files and directories.|

In this episode, we'll focus on the **Linux filesystem hierarchy**, not disk partitioning or filesystem formatting.

# Linux Filesystem Hierarchy

## Windows vs Linux Filesystem Structure

Let's first understand how Windows and Linux organize their files.

### Windows

Windows commonly uses separate drive letters.

```
This PC
│
├── C:\
│   ├── Windows
│   ├── Program Files
│   ├── Users
│   └── ProgramData
│
├── D:\
│   ├── Movies
│   └── Documents
│
└── E:\
    └── Backup
```

Each drive has its own drive letter.

### Linux

Linux uses a different approach.

It follows a unified directory structure that starts from a single directory called the **Root Directory**.

```
/
├── home
├── etc
├── var
├── usr
├── boot
├── dev
├── proc
├── root
├── tmp
└── opt
```

Everything is organized under `/`.

There are no C: or D: drive letters in the normal Linux directory hierarchy.

Different storage devices and filesystems can be attached to directories inside this tree using a process called mounting.

We'll cover partitions and mounting in our storage administration episode.

# The Root Directory `/`

The root directory is the starting point of the entire Linux filesystem hierarchy.

It is represented by a forward slash:

```
/
```

Every directory and file in the normal Linux filesystem tree exists under this root directory.

For example:

```
/
├── home
│   ├── student
│   └── admin
│
├── etc
│   ├── hostname
│   └── hosts
│
├── var
│   └── log
│
└── usr
    ├── bin
    └── share
```

Think of `/` as the main parent directory of the entire filesystem.

**Important:** `**/**` **vs** `**/root**`

These two are different.

|`/`|`/root`|
|---|---|
|Root directory of the entire filesystem.|Home directory of the root user.|
|Contains the main directory hierarchy.|Stores the root user's personal files and settings.|
|Starting point of Linux paths.|A directory located inside `/`.|

Do not confuse the root directory with the root user.

# Complete Linux Filesystem Hierarchy

Now let's understand the important directories one by one.

```
/
├── bin
├── boot
├── dev
├── etc
├── home
├── lib
├── lib64
├── media
├── mnt
├── opt
├── proc
├── root
├── run
├── sbin
├── srv
├── sys
├── tmp
├── usr
└── var
```

This is a simplified representation of a typical Linux filesystem hierarchy.

The exact directory structure can differ slightly between distributions.

# 1. User Directories

## `/home` — Regular Users' Personal Directories

The `/home` directory contains the personal directories of regular users.

For example:

```
/home
├── student
├── admin
└── developer
```

Each user generally gets their own home directory.

For example, if your username is `student`, your home directory will commonly be:

```
/home/student
```

Users store their personal files and data here.

Examples include:

- Documents.
    
- Downloads.
    
- Pictures.
    
- Videos.
    
- Personal projects.
    
- User-specific configuration files.
    

For example:

```
/home/student
├── Desktop
├── Documents
├── Downloads
├── Pictures
├── Videos
└── Projects
```

**Important:** The home directory is also represented by the tilde symbol `~` in the shell.

For the user `student`:

```
~
```

Represents:

```
/home/student
```

## `/root` — Root User's Home Directory

Remember the root user?

The root user is the superuser account in Linux with extensive administrative privileges.

Its home directory is:

```
/root
```

This is where the root user stores its personal files, configuration and other data.

For example:

```
/root
├── .bashrc
├── .profile
└── scripts
```

**Remember:** `/root` is not the root directory `/`. It is simply the home directory of the root user.

# 2. System Configuration

## `/etc` — System Configuration Files

This is one of the most important directories for Linux administrators.

The `/etc` directory contains system-wide configuration files.

These files control how different parts of the operating system and its services behave.

Examples:

```
/etc
├── hostname
├── hosts
├── fstab
├── passwd
├── group
├── shadow
├── ssh
└── network
```

Let's understand some important files.

|File / Directory|Purpose|
|---|---|
|`/etc/hostname`|Stores the system's hostname.|
|`/etc/hosts`|Contains local hostname-to-IP mappings.|
|`/etc/fstab`|Defines filesystems configured for mounting.|
|`/etc/passwd`|Contains user account information.|
|`/etc/group`|Contains group information.|
|`/etc/shadow`|Stores protected password hash information.|
|`/etc/ssh`|Contains SSH-related configuration.|

Why is `/etc` important?

Imagine you're managing a Linux server and need to:

- Configure SSH.
    
- Change hostname settings.
    
- Configure network-related services.
    
- Configure filesystem mounting.
    
- Manage system accounts.
    

You'll frequently work with configuration files inside `/etc`.

**Remember:** `**/etc**` **is one of the first places a Linux administrator should know.**

Be careful when modifying these files. Incorrect configuration can affect the entire operating system.

# 3. Variable Data and Logs

## `/var` — Variable Data

The name `/var` comes from the word variable.

It stores data that changes frequently while the system is running.

Examples include:

- System logs.
    
- Application logs.
    
- Cache files.
    
- Mail data.
    
- Spool data.
    
- Application state information.
    

Its structure looks something like this:

```
/var
├── cache
├── lib
├── local
├── log
├── mail
├── opt
├── spool
└── tmp
```

Let's understand some important locations.

|Directory|Purpose|
|---|---|
|`/var/log`|System and application log files.|
|`/var/cache`|Application cache data.|
|`/var/lib`|Variable state information used by applications and services.|
|`/var/spool`|Queued data for services such as printing and mail.|
|`/var/tmp`|Temporary files that are generally preserved longer than files in `/tmp`.|

### `/var/log` — System Logs

This is especially important for Linux administrators.

```
/var/log
├── syslog
├── auth.log
├── kern.log
└── apt
```

The exact files depend on the distribution and logging configuration.

Logs help administrators investigate:

- System errors.
    
- Authentication events.
    
- Service failures.
    
- Kernel messages.
    
- Application problems.
    

For example, imagine an SSH login is failing on your server.

You may investigate authentication-related logs to identify the problem.

We'll learn log analysis in our system administration and security episodes.

**Remember:** `**/var**` **contains changing system data, and** `**/var/log**` **is particularly important for troubleshooting.**

# 4. Applications and System Programs

## `/usr` — User Programs and Shared Resources

Despite its name, `/usr` is not the directory where regular users store their personal files.

It contains a large part of the software installed on the Linux system.

It includes executable programs, libraries, documentation and other shared resources.

Its structure looks like this:

```
/usr
├── bin
├── include
├── lib
├── lib64
├── local
├── sbin
├── share
└── src
```

Let's understand the important directories.

|Directory|Purpose|
|---|---|
|`/usr/bin`|Contains most user-executable programs.|
|`/usr/sbin`|Contains many system administration programs.|
|`/usr/lib`|Contains libraries and supporting program files.|
|`/usr/share`|Contains shared, architecture-independent data such as documentation and icons.|
|`/usr/local`|Used for software and resources installed locally by the administrator.|
|`/usr/include`|Contains header files used for software development.|
|`/usr/src`|May contain source code, including kernel-related source files.|

For example, many everyday Linux commands are available through `/usr/bin`.

And application documentation, icons and manual pages can be found under `/usr/share`.

**Important:** `/usr` is not the same as `/home`.

`/home` contains personal user data.

`/usr` contains much of the software and shared resources used by the system.

## `/usr/local` — Locally Installed Software

This directory deserves special attention.

`/usr/local` is intended for software and resources installed locally by the system administrator.

For example:

```
/usr/local
├── bin
├── etc
├── lib
├── sbin
└── share
```

A manually installed program might place its executable inside:

```
/usr/local/bin
```

This helps keep locally installed software separate from the normal distribution-managed software locations.

# 5. Understanding `/bin`, `/sbin` and `/lib`

Historically, Linux had separate directories for essential commands and libraries.

## `/bin` — Essential User Commands

The `/bin` directory traditionally contains essential user commands.

Examples include:

- `ls`
    
- `cp`
    
- `mv`
    
- `cat`
    
- `bash`
    

## `/sbin` — System Administration Commands

The `/sbin` directory traditionally contains essential system administration commands.

Examples include commands used for:

- System maintenance.
    
- Filesystem checks.
    
- System recovery.
    
- Shutdown operations.
    

## `/lib` — Essential Libraries

The `/lib` directory traditionally contains essential shared libraries and kernel modules required by important system programs.

These libraries allow programs to use common functionality without implementing everything themselves.

## Merged `/usr` Layout

There is something important about modern Linux distributions.

Many modern distributions use a layout called **merged** `**/usr**`.

In this arrangement, directories such as `/bin`, `/sbin` and `/lib` may be symbolic links pointing to locations under `/usr`.

For example:

```
/bin  → /usr/bin
/sbin → /usr/sbin
/lib  → /usr/lib
```

This means `/bin` may not be an independent directory containing separate copies of commands.

It may simply point to `/usr/bin`.

We'll verify this in our practical demonstration using Ubuntu.

# 6. Boot-Related Files

## `/boot` — Boot Files

In Episode 1, we learned how the Linux boot process works.

The `/boot` directory contains important files required for booting Linux.

Depending on the distribution and system configuration, it may contain:

- Linux kernel images.
    
- Initial RAM filesystem images (initramfs).
    
- Bootloader-related files.
    

Example:

```
/boot
├── vmlinuz
├── initrd.img
└── grub
```

Actual filenames and directory contents vary between distributions.

On some UEFI installations, the EFI System Partition may be mounted separately, commonly at `/boot/efi`.

**Remember:** `**/boot**` **contains important boot-related files.**

# 7. Device and Kernel Information

These directories are particularly interesting because they show how Linux exposes hardware and kernel information.

## `/dev` — Device Files

Linux provides special files that represent devices and certain kernel interfaces.

These are located inside:

```
/dev
```

Examples:

```
/dev
├── null
├── zero
├── random
├── tty
├── sda
└── nvme0n1
```

Let's understand a few examples.

|Device File|Purpose|
|---|---|
|`/dev/null`|Discards data written to it.|
|`/dev/zero`|Produces a stream of zero bytes when read.|
|`/dev/random`|Provides random data through the kernel's random-number interface.|
|`/dev/tty`|Represents the controlling terminal for a process, when one exists.|
|`/dev/sda`|Example of a disk device name.|
|`/dev/nvme0n1`|Example of an NVMe storage device name.|

Device names depend on the actual hardware and system configuration.

These are not ordinary text files. They are special device-related entries through which applications and users can interact with kernel-managed devices or interfaces.

**Remember:** `**/dev**` **contains device files and related interfaces.**

## `/proc` — Process and Kernel Information

This is one of the most interesting directories in Linux.

```
/proc
```

Unlike a normal directory containing files stored on your SSD, `/proc` is a virtual filesystem.

It exposes information about running processes and the kernel.

Examples:

```
/proc
├── cpuinfo
├── meminfo
├── uptime
├── mounts
└── 1
```

Let's understand some important entries.

|File / Directory|Purpose|
|---|---|
|`/proc/cpuinfo`|Provides CPU information.|
|`/proc/meminfo`|Provides memory information.|
|`/proc/uptime`|Shows system uptime information.|
|`/proc/mounts`|Shows information about mounted filesystems.|
|`/proc/1`|Contains information about the process with PID 1.|

You can also find numbered directories representing process IDs.

For example:

```
/proc/1
/proc/100
/proc/250
```

The actual process directories depend on which processes are currently running.

We'll use `/proc` again when learning process management and monitoring.

## `/sys` — Kernel and Device Information

Another important virtual filesystem is:

```
/sys
```

It exposes information about:

- Hardware devices.
    
- Device drivers.
    
- Kernel subsystems.
    
- System devices.
    
- Device relationships.
    

It provides a structured interface for inspecting and, for certain attributes, configuring kernel-managed devices and subsystems.

Like `/proc`, `/sys` is not an ordinary collection of files stored on your disk.

Its contents are exposed by the kernel.

**Important distinction:**

|`/proc`|`/sys`|
|---|---|
|Primarily exposes process and kernel information.|Primarily exposes devices, drivers and kernel subsystem information.|
|Contains process-specific directories and files such as `/proc/1`.|Contains device and subsystem hierarchies.|

Avoid modifying files in `/sys` unless you understand what the particular interface does.

# 8. Temporary and Runtime Directories

## `/tmp` — Temporary Files

The `/tmp` directory is used for temporary files created by users and applications.

For example, an application might create temporary files while performing an operation.

```
/tmp
├── temporary-file
├── application-data
└── installer-cache
```

Temporary files may be automatically removed depending on the system's cleanup configuration.

Some systems clean `/tmp` during startup, while others use periodic cleanup.

Don't use `/tmp` to store important data permanently.

## `/run` — Runtime Data

The `/run` directory stores temporary runtime information about the currently running system.

It may contain:

- Process ID files.
    
- Unix sockets.
    
- Service runtime information.
    
- Other data created since the system started.
    

Example:

```
/run
├── lock
├── user
└── systemd
```

Its contents are temporary and are cleared during boot.

# 9. Mount Points and Optional Software

## `/mnt` — Temporary Mount Point

Linux uses mounting to make another filesystem accessible through a directory in the existing directory tree.

The `/mnt` directory is commonly used as a temporary mount point.

For example, an administrator might manually mount another filesystem under:

```
/mnt
```

We will learn the actual mounting process in our storage administration lesson.

## `/media` — Removable Media

The `/media` directory is commonly used for removable storage devices.

For example:

- USB drives.
    
- External storage devices.
    
- Optical media.
    

A desktop Linux environment may automatically mount a USB drive somewhere under:

```
/media
```

### `/mnt` vs `/media`

|`/mnt`|`/media`|
|---|---|
|Commonly used for temporary or manually managed mounts.|Commonly used for removable media.|
|Often used by system administrators.|Often used by desktop environments and users.|

## `/opt` — Optional Application Software

The `/opt` directory is used for additional application software packages.

Some third-party applications install their files under `/opt`.

For example:

```
/opt
├── google
├── application-name
└── third-party-software
```

The exact directories depend on the installed applications.

## `/srv` — Service Data

The `/srv` directory is intended for data served by services running on the system.

For example, a server may organize website or FTP data under:

```
/srv
```

This directory becomes particularly relevant when configuring Linux servers and deploying services.

# 10. Complete Linux Filesystem Hierarchy

Let's bring everything together.

```
/
├── bin       → Essential user commands
├── boot      → Boot-related files
├── dev       → Device files
├── etc       → System configuration
├── home      → Regular users' personal directories
├── lib       → Essential shared libraries
├── lib64     → Libraries for alternate architecture formats, when present
├── media     → Removable media mount points
├── mnt       → Temporary mount point
├── opt       → Optional application software
├── proc      → Process and kernel information
├── root      → Root user's home directory
├── run       → Runtime system data
├── sbin      → System administration commands
├── srv       → Data served by system services
├── sys       → Kernel and device information
├── tmp       → Temporary files
├── usr       → Applications, libraries and shared resources
└── var       → Variable system data
```

This is a simplified representation based on the Filesystem Hierarchy Standard.

Some directories may be symbolic links, and some may only appear when the corresponding subsystem is installed.

# 11. Almost Everything Is a File in Linux

You've probably heard this famous Unix/Linux phrase:

**"Everything is a file."**

This describes an important design philosophy in Unix-like operating systems.

Regular documents and configuration files are files.

Devices can be represented through special device files.

Kernel and process information can be exposed through virtual filesystem interfaces such as `/proc` and `/sys`.

Linux also uses file-like interfaces such as pipes and sockets for communication.

But remember, not literally everything is an ordinary file stored on the SSD.

The phrase describes how Linux provides consistent interfaces to different system resources.

# 12. Practical Demonstration — Explore the Linux Filesystem

Now let's explore the actual filesystem on our Ubuntu 24.04 virtual machine.

We're going to inspect some important directories using the terminal.

### Step 1 — Navigate to the root directory

```
cd /
```

Check your current location:

```
pwd
```

Expected output:

```
/
```

### Step 2 — List the root directory

```
ls -lah /
```

You'll see the main directories of the Linux filesystem.

Identify:

```
boot
dev
etc
home
proc
root
run
tmp
usr
var
```

### Step 3 — Explore `/etc`

```
ls /etc
```

Now display the operating system information:

```
cat /etc/os-release
```

This file contains information about the Linux distribution and its version.

### Step 4 — Explore `/home` and `/root`

```
ls /home
```

Now inspect the root user's home directory:

```
ls -ld /root
```

Notice that `/root` is a separate directory from `/`.

### Step 5 — Explore system logs

```
ls -lah /var/log
```

You should see various log files and directories.

### Step 6 — Explore `/proc`

```
cat /proc/uptime
```

Now check memory information:

```
cat /proc/meminfo
```

These are examples of information exposed by the Linux kernel through the `/proc` virtual filesystem.

### Step 7 — Explore `/sys`

```
ls /sys
```

Explore some of the directories to see how Linux organizes device and kernel information.

### Step 8 — Understand merged `/usr`

Let's check whether `/bin`, `/sbin` and `/lib` are symbolic links.

```
ls -ld /bin /sbin /lib
```

Now execute:

```
readlink -f /bin
```

On a typical Ubuntu 24.04 installation using the merged `/usr` layout, the output should resolve to:

```
/usr/bin
```

This demonstrates how modern Linux distributions organize essential system programs.

### Step 9 — Understand mounted filesystems

Linux can attach different filesystems to directories within its unified directory tree.

Let's inspect the mount associated with the root directory:

```
findmnt /
```

This shows the filesystem mounted at `/`.

We'll explore storage devices, partitions, filesystem types and mounting in a future episode.

# 13. Break-It Segment — Where Would You Look?

Imagine you're working as a Linux system administrator.

You encounter different problems on your server.

Where would you look?

### Scenario 1

You need to change a system-wide configuration.

**Answer:**

```
/etc
```

### Scenario 2

Your application is generating errors and you need to investigate its log files.

**Answer:**

```
/var/log
```

### Scenario 3

You need to find a regular user's personal documents.

**Answer:**

```
/home
```

### Scenario 4

You need to inspect information about running processes.

**Answer:**

```
/proc
```

### Scenario 5

You need to inspect hardware devices and their kernel information.

**Answer:**

```
/sys
```

### Scenario 6

You want to identify boot-related files.

**Answer:**

```
/boot
```

This is how you should start thinking as a Linux administrator.

You need to know where information is

# Subscribe so you don't miss Episode 3 →

# Series playlist in the description .
