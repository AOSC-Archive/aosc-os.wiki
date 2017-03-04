# MIPS32/64 Installation

This guide will teach you how to install AOSC OS MIPS32/64 version to your MIPS computer.

Since MIPS is mostly used in embedded industry, Linux on MIPS is mostly designed to be just enough to fit into one specific platform. We try our best to make AOSC OS on MIPS be generic on all MIPS platforms based on our system requirements, but you may still find some platform-specific tricks, for example, [Loongson](https://en.wikipedia.org/wiki/Loongson) platforms.

Please note that AOSC OS on MIPS has ISA level restricted, and you may not run AOSC OS on all MIPS platforms. Please refer to [MIPS32/64 System Requirements](MIPS_System_Requirements) for more information.

## Documentation Map

- [Choosing a Tarball](#choosing-a-tarball)
  - [Bootable](#bootable)
  - [Non-bootable](#non-bootable)
- [Preparing an Installation Environment](#preparing-an-installation-environment)
  - [If You Are Using Loongson-based Computers...](#if-you-are-using-loongson-based-computers)
    - [Booting from USB Flash Disk](#booting-from-usb-flash-disk)
    - [Booting from CD/DVD](#booting-from-cd-dvd)
- [Preparing Partitions](#preparing-partitions)
- [Un-tar!](#un-tar)
- [Initial Configuration](#initial-configuration)
- [Bootloader Configuration](#bootloader-configuration)
  - [Using PMON](#using-pmon)
  - [Using GRUB](#using-grub)
- [User, and Post-installation Configuration](https://github.com/AOSC-Dev/aosc-os/wiki/MIPS_Installation#user-and-post-installation-configuration)
  - [Renaming Mr. aosc](https://github.com/AOSC-Dev/aosc-os/wiki/MIPS_Installation#renaming-mr-aosc)
  - [Resetting Password](https://github.com/AOSC-Dev/aosc-os/wiki/MIPS_Installation#resetting-password)
  - [Enabling Root](https://github.com/AOSC-Dev/aosc-os/wiki/MIPS_Installation#enabling-root)
  - [Setting System Timezone](https://github.com/AOSC-Dev/aosc-os/wiki/MIPS_Installation#setting-system-timezone)
  - [Setting System Language](https://github.com/AOSC-Dev/aosc-os/wiki/MIPS_Installation#setting-system-language)
  - [Setting System Hostname](https://github.com/AOSC-Dev/aosc-os/wiki/MIPS_Installation#setting-system-hostname)

## Choosing a Tarball

So far AOSC OS tarballs on MIPS32/64 have only non-bootable versions since we haven't tested our Linux Kernel for MIPS32/64.

### Bootable

AOSC OS provides no bootable images so far.

**Note**: Linux Kernel on MIPS platforms are _not generic_, because Linux Kernel on MIPS is mostly designed to support **one** specific platform every build (as described above). Although Linux Kernel on MIPS also supports Device Tree, not all platforms support it, e.g. Loongson platforms, whose support will be disabled if not selecting its specific configuration. Hence, **in the future** we may only provide bootable iamges for only one selected platform.

### Non-bootable

- Base
- BuildKit

We are not going to discuss the deployment of Container and BuildKit in this
guide, please check for the guide in
[AOSC Cadet Training](https://github.com/AOSC-Dev/aosc-os-abbs/wiki).

## Preparing an Installation Environment

It is impossible to install AOSC OS without a working Live environment or an
installed copy of Linux distribution on your local storage. Live disc images
are not yet available for AOSC OS.

For installing AOSC OS, you can choose the following distributions (which has Live environment and run on MIPS platforms):

- For **MIPS32** platforms:
  - [Debian 8 (Jessie)](https://www.debian.org/releases/jessie/debian-installer/) `mipsel` version
    - **Note**: According to [Debian MIPSPort Wiki](https://wiki.debian.org/MIPSPort), since Debian 9 (Stretch), the ISA level will be switched to _MIPS32R2_. However, AOSC OS for MIPS has ISA level of _MIPS-II_, which is still the same as Debian 8 (Jessie). So unless you can make sure that your device supports _MIPS32R2_ ISA, please download Debian 8 (Jessie) images. For more information, please go to our [MIPS System requirements](MIPS_System_Requirements) page.
- For **MIPS64** platforms
  - Debian 9 (Stretch) `mips64el` version
    - **Note**: So far Debian 9 is not released yet. You can download a daily image netboot image from [here](https://d-i.debian.org/daily-images/).

If you are using **Loongson-based** computers, you can also use:

- For **MIPS32 (Loongson 2E/2F)** platforms:
  - [Loongnix (Fedora 13)](http://ftp.loongnix.org/os/Fedora13-o32/rootfs/)
    - **Note**: This version seems to be deprecated.
- For **MIPS64 (Loongson 3A/3B)** platforms:
  - [Loongnix (Fedora 21 Remix)](http://www.loongnix.org/index.php/Loongnix) (zh_CN)
  - [Loongnix (CentOS 6.4)](http://ftp.loongnix.org/os/CentOS6.4/rootfs/)

Note that Loongnix can't run on other MIPS platforms.

After you've downloaded the ISO image, dump it to your USB flash drive (**Loongson users please skip these steps**):

```
# dd if=nameofimage.iso of=/dev/sdX bs=4M
```

Where:

- `nameofimage.iso` is the filename of your downloaded GParted Live ISO file.
- `/dev/sdX` is the device file for your USB flash disk.

And boot to it (see instructions below if you're using Loongson computers). **Be sure that you downloaded the corresponding version, or else you won't be able to enter AOSC OS chroot environment!**

### If You Are Using Loongson-based Computers...

On most Loongson platforms, the firmware is [PMON2000](http://www.opsycon.se/PMON2000/Main) (PMON in short), with modifications by [ICT CAS](http://english.ict.cas.cn/). PMON2000 is designed for embedded platforms, and has various kinds of features:

- General firmware features (e.g. initializing devices);
- Loads Linux Kernel directly from hard disk, USB drive, or network;
- Kernel debugger;

PMON by default read its configuration file `boot.cfg` from a storage device's first partition. It recognizes MBR as partition table, but does not execute MBR. Thus, you should prepare your USB device with the following instructions:

1. Create a new MBR partition table (`msdos` in GParted);
2. Mount your device and the ISO image;
  - Use `sudo mount -o loop nameofimage.iso /path/to/iso/mountpoint` to mount an ISO;
3. `cp -ar /path/to/iso/mountpoint/. /path/to/device` (**The `/.` is important!**);

#### Booting from USB Flash Disk

Switch on your computer with USB drive attached, and you should be able to see the boot menu. Select an item to boot into your LiveUSB.

If you did not see a boot menu, you may want to manually boot into your system. Press `Del` key when the boot splash appears, and you will see:

```
PMON>
```

Here are some instructions PMON receives:

- `devls`: DEVice LiSt;
- `dir`: DIRectory;
- `load`: Load executables. Kernel is loaded using this instruction;
- `initrd`: Load initialization RAM disk;
- `g`: Go (boot).

PMON2000 uses a GRUB-like method to specify device. Assume that you're going to boot Live on your USB device, you should type:

```
load (usb0,0)/boot/vmlinuz
initrd (usb0,0)/boot/initrd.img
args root=live:/dev/sdX rootfstype=auto ro rd.live.image quiet splash
```

Where `/dev/sdX` is the device file for your USB flash disk.

#### Booting from CD/DVD

Simply replace `(usb0,0)` to `(cd0,0)`, and `/dev/sdX` to `/dev/rdX`.

## Preparing Partitions

As described above, PMON utilizes MBR as partition table. It is relatively easy to use GParted, provided with GParted Live to configure your partitions. For more details on how to configure your partition with GParted, please refer to the [GParted Manual](http://gparted.org/display-doc.php?name=help-manual).

**Note**: One important thing is that you **MUST** create a `boot` partition for PMON to read `boot.cfg`. **The Boot partition must be the first partition, and must be `ext3` or `vfat`.**

## Un-tar!

Please refer to [MIPS Installation Guide: Un-tar!](MIPS_Installation#un-tar) since the steps are the same.

## Initial Configuration

Please refer to [MIPS Installation Guide: Initial Configuration](MIPS_Installation#initial-configuration) since the steps are the same.

## Bootloader Configuration

Now you should be able to configure your bootloader. You can either use GRUB or PMON (if you're using Loongson computers) to boot into AOSC OS.

**All commands below are run from within chroot.**

### Using PMON

Create `boot.cfg` in `/boot`. Assume that you've mounted the first partition as `/boot`, type in:

```
default 0
timeout 5
showmenu 1

title AOSC OS
    kernel (wdM,N)/vmlinux-aosc-main-x.x
    initrd (wdM,N)/initramfs-x.x-aosc-main.img
    args rw root=/dev/sdX rd rd.auto quiet splash
```

Where,

- `(wdM,N)` is the partition containing AOSC OS;
- `x.x` is the version of current Linux Kernel;
- `/dev/sdX` is the device file for the partition.

You can also use UUID instead of `/dev/sdX`.

### Using GRUB

GRUB is supported on Loongson platforms. This chapter is unfinished.

## User, and Post-installation Configuration

AOSC OS tarball releases comes with a default `aosc` user, and the `root` user
disabled. We recommend that you change the name and password of the default
user before you reboot into AOSC OS - while leaving the password empty for the
`root` user - you can always use `sudo` for your superuser needs.

The default password for `aosc` is `anthon`.

**All commands below are run from within chroot.**

### Renaming Mr. aosc

To rename the `aosc` account:

```
# usermod -d /home/username -l username -m aosc
```

Where `username` is the new name you would want to have for `aosc`.

### Resetting Password

To reset the password for your renamed `aosc` user:

```
# passwd username
```

Where `username` is your new user name.

### Enabling Root

Although strongly discouraged, you can enable the `root` user by setting a
password for `root`:

```
# passwd root
```

*Decent Linux users need not the root user.*

### Setting System Timezone

Timezone info are stored in `/usr/share/zoneinfo/<region>/<city>`.

```
# ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
```

### Setting System Language

AOSC OS enables all languages with UTF-8 encoding by default. In rare cases
where you (really) want to disable some languages or enable non UTF-8 encodings,
edit `/etc/locale.gen` as needed and execute `locale-gen` as root (which might
take a long time).

To set default language for all users, edit `/etc/locale.conf`. For example:

```
LANG=zh_CN.UTF-8
```

Or via the `localectl` command:

```
localectl set-locale "LANG=zh_CN.UTF-8"
```

### Setting System Hostname

To set a hostname for the system:

```
hostnamectl set-hostname yourhostname
```
