
Like the original Surface Go, the new **Surface Go 2** does not require any special kernel such as the Surface Kernel. The system works nicely out of the box on a modern Linux distro (tested on Manjaro Linux 20.0.1 GNOME Edition with the stock 5.6.x kernel).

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

### Dual-Boot Linux and Windows
Like the original Surface Go, the Surface Go 2 will not boot from _GRUB_ or _rEFInd_ after installing a Linux distribution alongside Windows 10. Use the `efibootmgr --bootorder` option to alter the boot order and set _GRUB_ or _rEFInd_ as the first boot option. Then **disable** the _Windows Boot Manager_ with the `efibootmgr --inactive` option. Both _GRUB_ and _rEFInd_ will auto-detect any Windows 10 installation and add it as a boot option in their boot menu.