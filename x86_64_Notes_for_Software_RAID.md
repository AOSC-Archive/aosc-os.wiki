Notes for Software RAID
=======================

Installing AOSC OS on software-RAID configuration may take several extra steps
after installing using the
[regular installation guide](https://github.com/AOSC-Dev/aosc-os/wiki/x86_64_Installation#choosing-a-tarball).

**All operations in this page are done from within chroot.**

Documentation Map
-----------------

- [Extra Initialization RAM Disk Configuration](https://github.com/AOSC-Dev/aosc-os/wiki/x86_64_Notes_for_Software_RAID#extra-initialization-ram-disk-configuration)
- [Extra Kernel Parameters](https://github.com/AOSC-Dev/aosc-os/wiki/x86_64_Notes_for_Software_RAID#extra-kernel-parameters)
- [MDADM Configuration](https://github.com/AOSC-Dev/aosc-os/wiki/x86_64_Notes_for_Software_RAID#mdadm-configuration)

Extra Initialization RAM Disk Configuration
-------------------------------------------

A initrd/initramfs is required for a system on an array to boot successfully.
Moreover, changes to the `dracut` configuration file is also required for the
generated initrd/initramfs to detect your software RAID setup.

Using your preferred text editor, edit `/etc/dracut`, and add the following
lines to the file:

```bash
# For MD-RAID support modules
add_dracutmodules+=" mdraid "
# Use generated mdadm.conf
mdadmconf="yes"
```

Extra Kernel Parameters
-----------------------

Open `/etc/default/grub` with your preferred text editor. On the line starting
with `GRUB_CMDLINE_LINUX_DEFAULT`, add `rd.auto rd.auto=1` inside the quotation
marks, save the file on exit - and regenerate GRUB configuration.

```
# grub-mkconfig -o /boot/grub/grub.cfg
```

MDADM Configuration
-------------------

Generate mdadm.conf with the following command:

```
# mdadm --detail --scan >> /etc/mdadm.conf
```
