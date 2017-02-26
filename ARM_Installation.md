ARMv7/AArch64 Installation
==========================

There really isn't any set way to install AOSC OS on various kinds of ARM
devices, this page serves as a index to guide you to various other guides for
specific devices.

Please refer to our ARM Board Support Package
[Wiki](https://github.com/AOSC-Dev/aosc-os-arm-bsps/wiki) for more information
on devices that AOSC OS currently supports, and their installation guides.

Tarballs?
---------

All tarballs provided in the [Download] page comes with a unconfigured mainline
Linux Kernel, it will not work on most devices without extra configuration, we
use the [aosc-mkrawimg](https://github.com/AOSC-Dev/aosc-mkrawimg) to create
device-specific images from them - using shell-based recipes.
