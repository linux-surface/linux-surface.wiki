This guide will take you through the process of installing Linux on a fresh Surface device, installing a patched kernel that will enable more functionality, then addressing device-specific quirks and issues.

Note that this guide is focused on Debian based distributions (e.g. Debian, Ubuntu, Pop!_OS, elementary OS, ...), so if you're using a different distribution, you may want to look at one of the following repositories:

- Arch Linux: https://github.com/dmhacker/arch-linux-surface
- Fedora: https://github.com/StollD/fedora-linux-surface
- Gentoo: https://www.phuntoo.org/surface

In any case, it is recommended you run the [`setup.sh`][setup.sh] script to install the recommended configuration files as detailed in the next section. You should also look at the [post-installation notes](#Post-Installation).

## Prerequisites

You will need:

- A Surface device (of course!)
- A USB drive to use as the install medium
- For some devices where the keyboard doesn't work without the patched kernel: A spare keyboard (and mouse/USB hub if necessary) so you can install the distribution.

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
   - Protip: You can use the `toram` boot param on Ubuntu (or `copytoram=y` on Arch) which will copy the resouces to RAM, allowing you to disconnect the USB and plug in an external keyboard.
    - gen7: If you are having issues with the boot process hanging, temporarily add `modprobe.blacklist=intel_lpss_pci` to the boot params (Press `e` on the bootloader screen). The custom kernel includes a patch for this issue.

## Surface Kernel Installation

After the previous step, you now have a bootable Linux distribution on your device, but on newer devices, a lot of features might not be working at this point. In this step you'll install the patched kernel with Surface drivers (and firmware & config files which paper over some of the device-specific quirks). We're working towards upstreaming as much of the changes as possible. 

There are multiple ways in which you can install and set up the linux-surface kernel:
- [You can build it from source.](#compiling-the-kernel-from-source)
- Install one of the pre-built releases we provide in the [releases][releases] section of this repo (for Arch- and Debian-based distributions)
- Use one of our [[binary package repositories|Package-Repositories]] (for Debian-, Arch- or Fedora-based distributions) which allows for automatic kernel updates via the package-manager of your distribution.

The actual installation steps are as follows:

1. Before you can start, you will need to install some required packages.
   On Debian based distributions, you can do this by simply running
   ```
   sudo apt install git
   ```

2. **Clone the repository.**
   To save some time, you can use the `--depth 1` flag.
   ```
   git clone --depth 1 https://github.com/linux-surface/linux-surface.git
   ```
   If you want to update this git repository later on, e.g. for re-running the `setup.sh` script, you can simply run `git pull` inside the repository.

3. Next, change into the `linux-surface` directory (`cd linux-surface`) and **run the setup script** via
   ```
   ./setup.sh
   ```
   Follow the instructions and make your choices.

4. **Download and install the required packages.**

   You can use one of the [[package repositories|Package-Repositories]] to install the kernel and libwacom package.

   Alternatively, you can also install them manually after
   downloading these files from the [releases][releases] section of this repo.

   For Debian:
   ```
   sudo dpkg -i linux-headers-[VERSION].deb linux-image-[VERSION].deb linux-libc-dev-[VERSION].deb
   ```

   For Arch:
   ```
   sudo pacman -U linux-surface-headers-[VERSION]-x86_64.pkg.tar.xz linux-surface-[VERSION]-x86_64.pkg.tar.xz
   ```

5. **Update your bootloader to point to the new kernel.**
   By default, the kernel is installed alongside the mainline one provided by your distribution. This way you have a backup kernel you can use if something goes wrong.
   Please refer to the instructions provided by your bootloader and/or distribution on how to re-configure the bootloader to boot from a custom kernel.

6. Finally, reboot your system and boot into the linux-surface kernel.
   **Please make sure that you actually booted into the right kernel by checking `uname -a` before opening any issues.** This should give you a version string containing `surface`. If not, your bootloader was not properly configured and you're still running the normal kernel.


## Post-Installation

Congratulations! You now have a Surface device running Linux.

After you've completed the installation process described above, there are a few things you may want to consider:

- You should install the proprietary firmware package of your distribution.
  This is usually called `linux-firmware` and is **required** for some of the functionality provided by this kernel (e.g. the touchscreen).
- You should install CPU microcode firmware for the latest CPU updates.
  - Debian/Ubuntu: `intel-microcode` or `amd64-microcode`
  - Arch: `intel-ucode` or `amd-ucode`
- Each device comes with it's own set of quirks that need some tweaking. Visit the [[Hardware|Supported-Devices-and-Features]] page, and look at your device's wiki page to find more instructions.
- You should set up and re-enable secure-boot. See the [[Secure Boot|Secure-Boot]] page for details.
- You may want to look at the additional [[Utilities and Packages|Utilities-and-Packages]].
  Specifically, you may want to install `libwacom-surface` for better stylus and touch support e.g. in Gnome, and if you're using a Surface Book 2 you may also want to look at the Surface DTX daemon, allowing you to better control the clipboard detachment system, and the `surface` command line utility via which you can control its discrete GPU.

### Touch controls
If you want to use touchscreen gestures (touch scroll, pinch zoom etc), you'll need to know a few things:
- At the time of writing, the latest kernel (5.4) breaks touchscreen support. You'll need to install a 5.3 series kernel if you want to use your touchscreen. You can use `dpkg` to remove the 5.4 kernel package on Debian-based systems, and manually download and install the [5.3 kernel release](https://github.com/linux-surface/linux-surface/releases/tag/v5.3.18-1) packages.
- You should make sure that you are running a Wayland desktop session, instead of an X11 / Xorg session. Wayland has native support for touch inputs, while Xorg essentially emulates a mouse pointer when you touch the screen. You can select the session type at your system's login screen.
- Currently, there is no such thing as system-wide support for touch gestures - it's up to the authors of individual applications to support touch controls. As such, you'll need to set up touch gestures on a per-application basis. By default, the system will behave as if you've clicked at the point of a single touch, or mouse-button dragged when you single-finger drag.
  - **Firefox** is configured with the environment variable `MOZ_USE_XINPUT2=1`. You can enable it by copying that assignment into `/etc/environment` and restarting.
  - **Visual Studio Code** uses the command-line switch `--touch-events`. One way to enable this is by editing `/usr/share/applications/code.desktop` and adding the switch to the `Exec` lines. This might also work for other Electron-based applications.

## Compiling the Kernel from Source

The following provides a short overview of how you can compile the linux-surface kernel for yourself.
Compiling the kernel is necessary if you want to make changes to the kernel itself, e.g. remove patches that you don't need, include new patches, or test other changes.
In general, we recommend you use one of the prebuilt packages if they are available for your distribution.

While preparing the sources and building the kernel itself works similarly on every distribution, the packaging steps are different.
As always, you should look at the documentation/wiki of your distribution for more information.
It is recommended that you obtain the kernel sources from https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git.
Example kernel configurations for Debian and Arch Linux can be found at https://github.com/linux-surface/kernel-configs.


### For Debian-Based Systems (Debian, Ubuntu, Pop!_OS, elementary OS, ...)

1. Install the required build-dependencies:
   ```
   sudo apt install build-essential binutils-dev libncurses5-dev libssl-dev ccache bison flex libelf-dev
   ```

2. Clone the kernel repository:
   ```
   git clone git://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git
   ```
   and change into its directory via `cd linux`.

   If you already have the sources checked out from a previous build and want to re-compile the kernel for an updated version, you can run `git fetch` inside the repository to update it and then follow the steps below.

3. Check out your desired version, e.g. via
   ```
   git checkout v5.3.14
   ```
   You usually want the latest version supported by the patches, so change this accordingly.
   It is recommended that you then create a new branch, e.g. via
   ```
   git switch -c v5.3.14-surface
   ```

4. Assuming you have cloned this repo to `~/linux-surface`, apply the patches via
   ```
   for i in ~/linux-surface/patches/[VERSION]/*.patch; do patch -p1 < $i; done
   ```

5. Configure your kernel.
   For Debian, you can use one of the configurations provided in https://github.com/linux-surface/kernel-configs.
   Check out the different branches for different kernel versions.
   For Debian based systems, you should choose the `debian-[version].config`
   If you choose one of the configurations from the repo, copy it to `.config`, e.g. via
   ```
   cp ~/linux-surface-kernel-configs/debian-5.3-x86_64.config .config
   ```
   If you did not choose a config from that repo, you should run one of the config targets in the makefile, e.g. via `make menuconfig`.

   By completing this step, you have set up the kernel sources and the configuration.
   The steps until here should be fairly similar on non-Debian based distributions.

6. Build the kernel `.deb` packages.
   For non-Debian-based distributions, please refer to the documentation of your distribution on how to build and package the kernel.
   For Debian-based distributions simply run
   ```
   make -j `getconf _NPROCESSORS_ONLN` deb-pkg LOCALVERSION=-linux-surface
   ```

7. Install the kernel packages, e.g. via
   ```
   sudo dpkg -i linux-headers-[VERSION].deb linux-image-[VERSION].deb linux-libc-dev-[VERSION].deb
   ```


### For Arch-Based Systems

Please refer to https://github.com/dmhacker/arch-linux-surface or have a look at the Arch Linux wiki.


[releases]: https://github.com/linux-surface/linux-surface/releases
[setup.sh]: https://github.com/linux-surface/linux-surface/blob/master/setup.sh
