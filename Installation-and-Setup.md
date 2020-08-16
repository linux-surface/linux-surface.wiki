This guide will take you through the process of installing Linux on a fresh Surface device, installing a patched kernel that will enable more functionality, then addressing device-specific quirks and issues.

Some distribution-specific instructions also exist. You may want to look at one of the following repositories:

- Gentoo: https://www.phuntoo.org/surface
- NixOS: https://github.com/hpfr/system/blob/2e5b3b967b0436203d7add6adbd6b6f55e87cf3c/hosts/linux-surface.nix

You should also read the [post-installation notes](#Post-Installation).

## Prerequisites

You will need:

- A Surface device (of course!)
- A USB drive to use as the install medium
- For some devices where the keyboard doesn't work without the patched kernel: A spare keyboard (and mouse/USB hub if necessary) so you can install the distribution.

Before you start, it's also heavily recommended to **update all firmware on Windows** via Windows Update. It should fix various hardware-level bugs.

## Installation

1. **Make a bootable USB**. Follow the your distribution's guide to make an install medium that will be used for installing Linux.
    - [Ubuntu instructions](https://tutorials.ubuntu.com/tutorial/tutorial-create-a-usb-stick-on-windows)
    - [Arch instructions](https://wiki.archlinux.org/index.php/USB_flash_installation_media)
    - [Fedora instructions](https://docs.fedoraproject.org/en-US/fedora/f31/install-guide/install/Preparing_for_Installation/#sect-preparing-boot-media)
2. **Shrink the windows partition**. (This step can be skipped if you don't want to keep a Windows install).
    - Go to Control Panel -> System and Security -> Administrative Tools -> Computer Management -> Storage -> Disk Management.
    - Right click on the Windows partition and shrink the volume as much as you'd like (a minimum of 50 GB is recommended).
3. **[Disable secure boot](https://docs.microsoft.com/en-us/windows-hardware/manufacture/desktop/disabling-secure-boot)**. (Can be re-configured and re-enabled after installation, as detailed on the [[Secure Boot|Secure-Boot]] page).
4. **[Boot into UEFI to change the boot order to allow booting from USB](https://support.microsoft.com/en-us/help/4023511/surface-boot-surface-from-a-usb-device)**
5. **Install your distribution via a bootable USB.**
   - You can use the `toram` boot param on Ubuntu (or `copytoram=y` on Arch) which will copy the resouces to RAM, allowing you to disconnect the USB and plug in an external keyboard.
    - gen7: If you are having issues with the boot process hanging (and your linux is older than 5.5), **temporarily** add `modprobe.blacklist=intel_lpss_pci` to the boot params (Press `e` on the bootloader screen) for the duration of the install. The custom kernel includes a patch for this issue, and **[forgetting to remove the parameter afterwards will break things](https://github.com/linux-surface/linux-surface/issues/53#issuecomment-581180000)**.

## Surface Kernel Installation

After the previous step, you now have a bootable Linux distribution on your device, but on newer devices, a lot of features might not be working at this point. In this step you'll install the patched kernel with Surface drivers (and firmware). We're working towards upstreaming as much of the changes as possible.

Before installing the custom kernel, make sure that you have installed the DKMS version of any out-of-tree kernel module that you have installed (`zfs` -> `zfs-dkms`, `nvidia` -> `nvidia-dkms` etc.). Otherwise these modules will not work with the custom linux-surface kernel.

There are multiple ways in which you can install and set up the linux-surface kernel:
- Use one of our [[binary package repositories|Package-Repositories]] (for Debian-, Arch- or Fedora-based distributions) which allows for automatic kernel updates via the package manager of your distribution.
- Install one of the pre-built releases we provide in the [releases][releases] section of this repo (for Debian-, Arch- or Fedora-based distributions)
- [[You can build it from source.|Compiling-the-Kernel-from-Source]]

The recommended route uses package repositories:

1. **[[Add the package repository|Package-Repositories]].**

2. **Install the required packages.**

   - For Arch:
     ```
     sudo pacman -S linux-surface-headers linux-surface surface-ipts-firmware iptsd
     ```
     If you have Secure Boot set up, run this command for installing the signing key for linux-surface:
     ```
     sudo pacman -S linux-surface-secureboot-mok
     ```
     Do **not** run it if you don't have Secure Boot setup (i.e. only run it if the stock kernel boots with Secure Boot set to "Microsoft + 3rd Party" in the UEFI)

     _Note:_ You will need an AUR helper (e.g. `yay`) to install the `linux-surface-secureboot-mok` package due to dependencies in AUR.
     You will also need an AUR helper if you plan to install the `libwacom-surface`, `surface-dtx-daemon`, or `surface-control` packages as they are provided via AUR.

   - For Debian:
     ```
     sudo apt-get install linux-headers-surface linux-image-surface surface-ipts-firmware libwacom-surface iptsd
     ```
     If your distribution supports Secure Boot, run this command for installing the signing key for linux-surface:
     ```
     sudo apt-get install linux-surface-secureboot-mok
     ```
     Do **not** run it if your distro doesn't support Secure Boot (i.e. only run it if the stock kernel boots with Secure Boot set to "Microsoft + 3rd Party" in the UEFI)

   - For Fedora:
     ```
     sudo dnf install kernel-surface surface-firmware surface-secureboot iptsd
     sudo dnf install --allowerasing libwacom-surface
     ```

     On Fedora, the last three versions of the stock kernel are kept around as a fallback in case a new update turns out to be broken. If you want the same behaviour for the surface kernel, run the following command.

     **Note**: This is **not** recommended as it can lead to unnormal behaviour by the package manager. Unless you know what you are doing you should only keep one version of the surface kernel around, and use the up to 4 stock kernels as a backup.
     ```
     sudo dnf config-manager --save --setopt='installonlypkgs=installonlypkg(kernel-surface)'
     ```

   With kernel 5.8 and later, you also need to install `iptsd` for touch support and **enable the iptsd daemon** (`sudo systemctl enable iptsd.service`).

3. **Update your bootloader to point to the new kernel.**
   By default, the kernel is installed alongside the mainline one provided by your distribution. This way you have a backup kernel you can use if something goes wrong.
   Please refer to the instructions provided by your bootloader and/or distribution on how to re-configure the bootloader to boot from a custom kernel.

4. Finally, reboot your system and boot into the linux-surface kernel.
   **Please make sure that you actually booted into the right kernel by checking `uname -a` before opening any issues.** This should give you a version string containing `surface`. If not, your bootloader was not properly configured and you're still running the normal kernel.


## Post-Installation

Congratulations! You now have a Surface device running Linux.

After you've completed the installation process described above, there are a few things you may want to consider:

- You should install the proprietary firmware package of your distribution.
  This is usually called `linux-firmware` and is **required** for some of the functionality provided by this kernel (e.g. the touchscreen).
- You should install CPU microcode firmware for the latest CPU updates.
  - Debian/Ubuntu: `intel-microcode` or `amd64-microcode`
  - Arch: `intel-ucode` or `amd-ucode`
- **Each device comes with its own set of quirks that need some tweaking. Visit the [[Hardware|Supported-Devices-and-Features]] page, and look at your device's wiki page to find more instructions.**
- You should set up and re-enable secure-boot. See the [[Secure Boot|Secure-Boot]] page for details.
- If you're having problems with wifi randomly failing, check mwifiex related sections in [Known Issues and FAQ page](https://github.com/linux-surface/linux-surface/wiki/Known-Issues-and-FAQ).
- If you're having problems with bluetooth waking the device up from suspend [add a sleep script](https://github.com/linux-surface/linux-surface/wiki/Known-Issues-and-FAQ#sleep-script).
- You may want to look at the additional [[Utilities and Packages|Utilities-and-Packages]].
  - Install `libwacom-surface` for better stylus and touch support e.g. in Gnome
  - If using a Surface Book 2:
    - Surface DTX daemon, allowing you to better control the clipboard detachment system
    - `surface` command line utility via which you can control its discrete GPU.

### Setting your clock to localtime to fix dual-boot time skew

Windows stores the hardware clock as localtime, whereas Linux and other OS-es typically use UTC. When dual-booting this can cause the time to skew. The easiest way to fix this is by configuring Linux to use localtime:

```
sudo timedatectl set-local-rtc 1
sudo hwclock --systohc --localtime
```

### Touch controls
If you want to use touchscreen gestures (touch scroll, pinch zoom etc), you'll need to know a few things:

- The latest kernel (5.5+) breaks multi-touch support. You'll need to install either a 4.19 (LTS) kernel or a 5.3 series kernel if you want to use multi-touch (note that 5.3 is EOL, meaning you won't receive any security updates; 4.19 is a long-term-support release that will continue to receive security updates until end of 2020). The LTS kernel can be installed via the `-lts` suffix on the kernel packages (e.g. `linux-image-surface-lts` and `linux-headers-surface-lts` on Debian). If you choose to go with the 5.3 kernel, you'll have to manually download and install a [5.3 kernel release](https://github.com/linux-surface/linux-surface/releases/tag/v5.3.18-1).
- **The latest kernel works with either single-touch OR pen support (you have to choose one or the other). By default pen support is enabled.** If you want to switch to single-touch create a file under `/etc/modprobe.d/ipts.conf`:
   ```
   options ipts singletouch=y
   ```
- You should make sure that you are running a Wayland desktop session, instead of an X11 / Xorg session. Wayland has native support for touch inputs, while Xorg essentially emulates a mouse pointer when you touch the screen. You can select the session type at your system's login screen.
- Currently, there is no such thing as system-wide support for touch gestures - it's up to the authors of individual applications to support touch controls. As such, you'll need to set up touch gestures on a per-application basis. By default, the system will behave as if you've clicked at the point of a single touch, or mouse-button dragged when you single-finger drag.
  - **Firefox** is configured with the environment variable `MOZ_USE_XINPUT2=1`. You can enable it by copying that assignment into `/etc/environment` and restarting.
  - **Visual Studio Code** uses the command-line switch `--touch-events`. One way to enable this is by editing `/usr/share/applications/code.desktop` and adding the switch to the `Exec` lines. This might also work for other Electron-based applications.

[releases]: https://github.com/linux-surface/linux-surface/releases

#### What devices use IPTS and what devices don't?
- Note that as of writing, SP4/SP5/SP6/SP7, SB1/SB2,  SL1/SL2/SL3 and Surface Studio 1 devices use IPTS driver (non-upstream driver supported by linux-surface kernel). Other devices such as SP1/SP2/SP3 and Surface 3 / Surface Go don't use IPTS and their touchscreen features are each supported upstream.
  (FIXME: Does Surface Studio 2 use IPTS ?)