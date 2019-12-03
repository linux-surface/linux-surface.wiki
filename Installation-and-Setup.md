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
   git clone --depth 1 https://github.com/qzed/linux-surface.git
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


[releases]: https://github.com/qzed/linux-surface/releases
[setup.sh]: https://github.com/qzed/linux-surface/blob/master/setup.sh
