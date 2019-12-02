Please open new issues in [jakeday/linux-surface](https://github.com/jakeday/linux-surface), we will move them to the appropriate repository if necessary.


## Support for other Distributions

This repository is mainly focused on Debian.
Additional support for other distributions is provided by the following projects:

- https://github.com/dmhacker/arch-linux-surface:
  Arch Linux support.
- https://github.com/StollD/fedora-linux-surface:
  Fedora support.
- https://www.phuntoo.org/surface
  Gentoo support.


## Tools and Utilities

Please refer to the [[utilities and packages|Utilities-and-Packages]] page for more information.

- https://github.com/qzed/linux-surface-control:
  The `surface` command-line tool for various purposes, such as controlling the dGPU and performance mode on the Surface Book 2.
  Currently only relevant for the Surface Book 2.
- https://github.com/qzed/linux-surface-dtx-daemon:
  Detachment system (DTX) daemon for the Surface Book 2.
  This allows you to run scripts (e.g. for unmounting USB devices) before the clipboard can be detached from the base of the Surface Book 2.
  Also speeds up the detachment process as it, without this daemon, will wait for a time-out.


## Firmware

- https://github.com/StollD/linux-surface-firmware:
  Firmware for various Surface devices.
  Allows you to update the firmware of your Surface device from Linux via the `fwupd` utility.
  Also provides a repository for automatic firmware updates.
  Please look at the README before attempting to update the firmware.
  Use at your own risk.


## Repositories for Automatic Updates

Please refer to the [[package repositories|Package-Repositories]] page for more information and how to use them.

- https://tmsp.io/git/linux-surface/debian:
  Git instace for Debian binary package repository, provided by @StollD and updated by @StollD and @qzed.
- https://tmsp.io/git/linux-surface/arch:
  Git instace for Arch Linux binary package repository, provided by @StollD and updated by @StollD and @qzed.
- https://github.com/StollD/fedora-linux-surface:
  Git instance for Fedora repository and package `.spec` files provided by @StollD.
- https://git.neverserio.us/repo/phuntoo:
  Git instance contiaining Gentoo `.ebuild`s, provided by @phunyguy.
  See https://www.phuntoo.org/surface for more information.


## Kernel and Kernel-Patches

### Patches included in this repository

- https://github.com/qzed/linux-surface-kernel:
  Main development repository.
  Patches will be developed there and moved over here if considered stable.
- https://github.com/qzed/linux-surface-kernel-configs:
  Repository for kernel configuration files.
  Look here for configurations if you want to build your own kernel with the linux-surface patches.
  Currently only Arch Linux and Debian configs are provided, which are based on the respective default configs of those distributions.
- https://github.com/qzed/linux-surfacegen5-acpi:
  Main development repository for surface-acpi.
  This repository contains patches required for the Surface ACPI drivers and a module version of this driver, which contains additional debug functionality.
- https://github.com/qzed/linux-surfacegen5-button-driver:
  Main development repository for the button driver of newer Surface devices.
  This driver will land in Linux 5.4, thus the repository is now mostly irrelevant.
- https://github.com/qzed/linux-surfacebook2-mshw0153:
  Main development repository for the driver for the dGPU hot-plug system.
  Currently only relevant for the Surface Book 2, the Surface Book 1 is not supported yet.
  This driver allows the dGPU of the Surface Book 2 to be powered off and on via the command line, to help acheive lower power consumption.

### Additional patchsets

- https://github.com/kitakar5525/linux-surface-patches:
  Customized patches by @kitakar5525, including patches for Chrome OS.


## Other

- https://github.com/qzed/linux-surface-secure-boot-mok:
  Debian and Arch Linux packages for automatic enrollment of the secure-boot key for binary releases of this kernel.
  Included in the respective binary package repositories.
- https://github.com/qzed/libwacom:
  Libwacom fork with patches to support Microsoft Surface devices.
  Required for pen/touchscreen input rotation on Gnome.
  For pre-compiled packages refer to the package repositories and the Arch User Repository.
- https://github.com/StollD/split-stylus:
  Splits the stylus events into two seperate devices (pen + eraser). 
  Required to restore eraser functionality on `libinput >= 1.14`
