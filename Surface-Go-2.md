
Like the original Surface Go, the **Surface Go 2** does not require any special kernel such as the Surface Kernel to work almost perfectly on a modern Linux distro (tested on Manjaro Linux 20.0.1 GNOME Edition with the stock 5.6.x kernel).
Apart from the cameras, almost everything works out of the box and requires only a few tweaks, which makes the Surface Go 2 a pretty ideal Linux tablet.

### Installing Linux alongside Windows
Power on the device while holding down the _VOLUME UP_ button to access the system's UEFI BIOS and disable _Secure Boot_ in the _Security_ tab. In the _Boot configuration_ tab, configure the boot device order to have "USB Storage" on top and make sure "Enable Boot from USB devices" is enabled. Then exit the UEFI and reboot into Windows.

In Windows, disable "Fast boot" in the _Power_ options and resize the Windows partition in _Disk Management_ to make room for Linux. Attempting to resize the Windows partition in Linux with partitioning tools such as _GParted_ or _GNOME Disks_ may break your Windows installation. You have been warned!

To install a Linux distribution on the Surface Go 2, connect the USB install media to the USB-C port and power on the Surface Go 2 while holding down the _VOLUME DOWN_ button. This displays a Boot Menu which should include your USB install media.

Some distributions' install media won't appear in the Boot Menu of the Surface Go 2. In this case, boot into Windows, then hold down the _SHIFT_ key while clicking on _Restart_ in the Start Menu. This brings up a few options, among them the option to "Use a device". Clicking on this option should present all bootable devices on your system and one of them should be your Linux distribution's install media. The boot loader shown is not necessarily named after the distribution, Ubuntu's boot loader is called "Linpus Lite", for instance. Select the boot loader of your distribution to reboot and proceed with the installation as usual.

### Dual-Booting Linux and Windows
Like the original Surface Go, the Surface Go 2 will probably not boot from _GRUB_ or _rEFInd_ after installing a Linux distribution alongside Windows 10 and your new Linux installation will probably not appear in the device's Boot Menu. I guess that the nice people at Micro$oft don't like Linux as much as they pretend to...

To fix this, boot into Windows and restart while holding down the _SHIFT_ key as explained above to reboot into your new Linux installation.

Open a terminal and use the `efibootmgr --bootorder` option to alter the boot order and set _GRUB_ or _rEFInd_ as the first boot option. So if `efibootmgr` shows an output such as mine:

> BootCurrent: 0003
> Timeout: 0 seconds
> BootOrder: 0003,0000,0001,2001,2002
> Boot0000* rEFInd Boot Manager
> Boot0001* Manjaro
> Boot0003* Windows Boot Manager
> Boot2001* EFI USB Device
> Boot2002* EFI Network

You would enter `sudo efibootmgr --bootorder 0000,0001,0003,2001,2002` to put the rEFInd Boot Manager on top of the boot list.

This workaround will probably fail as well and after the next boot, _Windows Boot Manager_ will be in the first position of the boot order again. Thank you, Micro$oft, for making this unnecessarily complicated!

I found that the only workaround my installation  **disable** the _Windows Boot Manager_ with the `efibootmgr --inactive` option. Both _GRUB_ and _rEFInd_ will auto-detect any Windows 10 installation and add it as a boot option in their boot menu.

### WiFi
The Surface Go 2 comes with the _Intel WiFi 6 AX200 series_ adapter, which works out of the box on recent kernels.

### Suspend (S3 Sleep) / Modern Standby (S0iX)
_Suspend_ (S3 Sleep) and _Modern Standby_ (S0iX) both work flawlessly. _Suspend_ consumes less battery than _Modern Standby_, but takes slightly longer to resume from standby. _Modern Standby_ resumes almost immediately when opening the Type Cover, whereas _Suspend_ needs the power button to be pressed to resume from standby.

To check which standby mode is currently active on your system:

`# cat /sys/power/mem_sleep`

The system returns:

`[s2idle] deep`

This tells us that the Surface Go 2 defaults to `s2idle`, which means _Modern Standby_. In order for it to _Suspend_ and consume less battery during standby, add `mem_sleep_default=deep` to your kernel parameters.

### LTE
The LTE version of the Surface Go 2 features the same _Qualcomm Snapdragon X16_ modem as the Surface Pro 2017 and the original Surface Go. Please refer to the following thread to make it work on Linux:

[LTE / 4G / mobile support](https://github.com/jakeday/linux-surface/issues/306)
