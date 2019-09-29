The following repositories aim to help you keep your kernel and accompanying software up-to-date.
To this end, the Debian, Arch Linux, and Fedora repositories provide the latest kernels pre-compiled as binary packages and pre-signed for secureboot (see the [[secure boot|Secure-Boot]] page).


## Debian Repository

The repository for Debian based distribution (including Ubuntu) is provided by @StollD (and updated by @StollD and @qzed) and can be found at https://tmsp.io/fs/repos/debian/linux-surface/.
Before adding the repository itself, you should import the keys we use to sign the packages.
To do this, run the following two commands:

```
wget -qO - https://raw.githubusercontent.com/qzed/linux-surface/master/keys/qzed.asc \
    | sudo apt-key add -
```
and
```
wget -qO - https://tmsp.io/fs/tmsp.asc | sudo apt-key add -
```

After this, you can add the repository itself by running

```
 wget -qO - https://tmsp.io/fs/repos/debian/linux-surface/linux-surface.list \
    | sudo tee /etc/apt/sources.list.d/linux-surface.list
```

For more information on custom repositories, please have a look
https://wiki.debian.org/SourcesList#Editing_software_sources.


## Arch Linux Repository

The repository for Arch Linux based distribution is provided by @StollD and updated by @qzed, and can be found at https://tmsp.io/fs/repos/arch/linux-surface/.
This repository provides only binary kernel packages as well as the secure boot key.
The utilities and tools (i.e. `surface-dtx-daemon`, `surface-control`, and `libwacom-surface`) can be found in the Arch user repository (AUR).
Pre-compiled packages of the surface control utility and the DTX daemon are available under the `-bin` suffix (i.e. `surface-control-bin`).

Before adding this repository, you should first add the key used to sign the packages in it.
You can do this by running the following commands:

```
wget -qO - https://raw.githubusercontent.com/qzed/linux-surface/master/keys/qzed.asc \
    | sudo pacman-key --add -
```
It is recommended that you now fingerprint it by running
```
sudo pacman-key --finger luzmaximilian@gmail.com
```
and in a final step, you have to locally sign the key to trust it via
```
sudo pacman-key --lsign-key luzmaximilian@gmail.com
```

More infos on this process can be found at https://wiki.archlinux.org/index.php/Pacman/Package_signing#Adding_unofficial_keys.
You can now add the repository by editing `/etc/pacman.conf` and adding
```
[linux-surface]
Server = https://tmsp.io/fs/repos/arch/$repo/
```
at the end of the file.
See https://wiki.archlinux.org/index.php/Pacman#Repositories_and_mirrors for details.


## Fedora Repository

The repository for Fedora based distributions is provided by @StollD and can be found at https://tmsp.io/fs/repos/fedora/linux-surface/.
You can add and enable this repository by running

```
sudo dnf config-manager \
    --add-repo=https://tmsp.io/fs/repos/fedora/linux-surface/linux-surface.repo
```
and
```
sudo dnf config-manager --enablerepo linux-surface
```

For more information, please have a look at https://github.com/StollD/fedora-linux-surface#installing-the-repository.


## Gentoo Overlay

A package overlay for Gentoo is provided by @phunyguy, with instructions on how to use it at https://www.phuntoo.org/overlay.
You may also want to look at his [wiki page](https://www.phuntoo.org/surface) for running Gentoo on Microsoft Surface devices.
