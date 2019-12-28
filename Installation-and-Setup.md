There are multiple ways in which you can install and set up the linux-surface kernel.
You can build it from source, install one of the pre-built releases we provide in the [releases][releases] section of this repo (for Arch- and Debian-based distributions), or use one of our [[binary package repositories|Package-Repositories]] (for Debian-, Arch- or Fedora-based distributions) which allows for automatic kernel updates via the package-manager of your distribution.
To set up the package repository, refer to the [[Package Repositories|Package-Repositories]] page.
Further installation details will be discussed here.

Note that this repository is focussed on Debian based distributions (e.g. Debian, Ubuntu, Pop!_OS, elementary OS, ...), so if you're using a different distribution, you may want to look at one of the following repositories:

- Arch Linux: https://github.com/dmhacker/arch-linux-surface
- Fedora: https://github.com/StollD/fedora-linux-surface
- Gentoo: https://www.phuntoo.org/surface

In any case, it is recommended you run the [`setup.sh`][setup.sh] script to install the recommended configuration files as detailed in the next section.
You may also want to look at the post-installation notes.


## Basic Installation

The following instructions are aimed at Debian based distributions (e.g. Debian, Ubuntu, Pop!_OS, elementary OS, ...).
In general, this should however also work on most of the other distributions if you say `no` whenever prompted to install a binary package (i.e. `libwacom-surface` and the kernel packages) and install them yourself (e.g. via one of the [[package repositories|Package-Repositories]]).
See [[Utilities and Packages|Utilities-and-Packages]] for more details on the utilities.

Note that to boot the linux-surface kernel you either have to set up secure-boot up or disable it completely (if you did not have to do this already for installing your desired Linux distribution).
It is recommended that you set up secure-boot as detailed on the [[Secure Boot|Secure-Boot]] page.

The actual installation steps are as follows:

1. Before you can actually start, you will need to install some required packages.
   On Debian based distributions, you can do this by simply running
   ```
   sudo apt install git curl wget sed
   ```

2. Clone this repository.
   To save some time, you can use the `--depth 1` flag.
   ```
   git clone --depth 1 https://github.com/linux-surface/linux-surface.git
   ```
   If you want to update this git repository later on, e.g. for re-running the `setup.sh` script, you can simply run `git pull` inside the repository.

3. Next, change into the `linux-surface` directory (`cd linux-surface`) and run the setup script via
   ```
   sudo ./setup.sh
   ```
   Follow the instructions and make your choices.
   If you have/intend to set up the kernel and libwacom package via one of the package repositories, say `no` to installing them.
   Alternatively, you can also install them manually via (for Debian)
   ```
   sudo dpkg -i linux-headers-[VERSION].deb linux-image-[VERSION].deb linux-libc-dev-[VERSION].deb
   ```
   after downloading these files from the [releases][releases] section of this repo.

4. Finally, you will need to re-boot your system and boot into the linux-surface kernel.
   Please make sure that you actually boot in the right kernel via `uname -a` before opening any issues.
   This should give you a version string containing `surface`.
   If not, you may need to configure your bootloader.
   For this, please refer to the instructions provided by your bootloader and/or distribution.


## Post-Installation

After you've completed the installation process described above, there are a few things you may want to consider:

- If you have not done so already, you should install the proprietary firmware package of your distribution.
  This is usually called `linux-firmware` and is required for some of the functionality provided by this kernel (e.g. the touchscreen).
- You should set up secure-boot. See the [[Secure Boot|Secure-Boot]] page for details.
- You may want to look at the additional [[Utilities and Packages|Utilities-and-Packages]].
  Specifically you may want to install `libwacom-surface` for better stylus and touch support e.g. in Gnome, and if you're using a Surface Book 2 you may also want to look at the Surface DTX daemon, allowing you to better control the clipboard detachment system, and the `surface` command line utility via which you can control its discrete GPU.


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
