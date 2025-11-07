## Device does not boot the USB during installation

Follow the steps below should in case the USB does not boot the install media:
1. Use [Ventoy](https://www.ventoy.net/en/download.html) with MBR, NTFS and no Secure Boot as the boot media.
2. Disable Secure Boot on Surface device from BIOS (You enter the BIOS by pressing and holding the "Volume Up"/F4 button as you press the power button).
3. Boot from Ventoy, make sure you choose `grub2` at the menu! (Instructions can be found [here](https://www.ventoy.net/en/doc_grub2boot.html)).
4. Install the distro of choice.
5. After installation on Surface, either do not reboot or boot from Live-CD once again; The surface will not boot with the stock Linux kernel! Ensure you have internet connection for the rest of the steps.

You will now manually pre-install the Linux kernel from the Live ISO into the installation on the drive. Run the following commands from a terminal:
```sh
sudo chroot /mnt/sysimage/
```
Afterwards, follow the [installation instructions for installing the surface kernel](https://github.com/linux-surface/linux-surface/wiki/Installation-and-Setup#surface-kernel-installation).

Once that is done, update the bootloader (assuming you use grub):
```sh
grub2-mkconfig -o /boot/grub2/grub.cfg
```

## Screen tearing when scrolling

Add `i915.enable_psr=0` to your kernel boot parameters. This will disable Intel PSR (Panel Self-Refresh) which will slightly increase power consumption, but get rid of scrolling artifacts on the Surface Laptop Go.


## Touchpad unresponsive when waking from hibernate

Not a great solution here is a systemd script that unloads and reloads the 'hid-multitouch' driver on hibernate wake, which fixes the issue.

First, add a script to reload the `hid-multitouch` module, with the contents below.
You can place this, for example, at `/usr/local/bin/reload-hid-multitouch.sh`.
```sh
#!/bin/sh
sudo modprobe -r hid-multitouch && sudo modprobe hid-multitouch
```
Do not forget to mark the script as executable (e.g. by running `chmod +x /usr/local/bin/reload-hid-multitouch.sh`).

Next, add a new file with the contents below under `/etc/systemd/system/` (e.g. `/etc/systemd/system/reload-hid-multitouch.service`).
If you have chosen a different path to store your script, change the `ExecStart` line accordingly.
```
[Unit]
Description=Run restart_touch.sh
#After=suspend.target
After=hibernate.target
#After=hybrid-sleep.target

[Service]
ExecStart=/usr/local/bin/reload-hid-multitouch.sh

[Install]
#WantedBy=suspend.target
WantedBy=hibernate.target
#WantedBy=hybrid-sleep.target
```

Finally, run `systemctl daemon-reload` to apply the changes. 
