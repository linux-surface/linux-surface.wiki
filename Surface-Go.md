### WiFi firmware

The upstream wifi firmware included in `linux-firmware` is buggy. To fix networking, you have to replace the firmware:

- Remove `/usr/lib/firmware/ath10k/QCA6174/hw{2.1,3.0}/board-2.bin`
- Replace `/usr/lib/firmware/ath10k/QCA6174/hw{2.1,3.0}/board.bin` with http://www.killernetworking.com/support/K1535_Debian/board.bin
- Specify `options ath10k_core skip_otp=y` in `/etc/modprobe.d/ath10k.conf`

### LTE

See [[this page|Surface-Go-2#enabling-the-lte-modem]] for setup information.

### SD card reader breaks S0ix

There is a report [1] that the SD card reader prevents the system from reaching S0ix power states, thus causes higher power draw during suspend (s2idle). If you're not using the SD card reader, you can disable it in the UEFI settings to save power.

If you know more about this issue like the following:
- confirmation that the SD card reader really breaks S0ix
- report that actually SD card reader doesn't break S0ix
- dmesg log
- fix to this issue

let us know by opening an issue (or posting to the existing issue if already exists.) or IRC channel.

To check the S0ix achievement, take a look at this FAQ
- https://github.com/linux-surface/linux-surface/wiki/Known-Issues-and-FAQ#general-info-about-s0ix

### Dual-Booting Linux and Windows

The Surface Go will probably not boot from GRUB or rEFInd after installing a Linux distribution alongside Windows 10 and your new Linux installation will not appear in the device's Boot Menu.

For more details about this problem, check the corresponding section in the Surface Go 2 Wiki page [2].

[1] https://github.com/jakeday/linux-surface/issues/554#issuecomment-682290246  
[2] https://github.com/linux-surface/linux-surface/wiki/Surface-Go-2#dual-booting-linux-and-windows
