Like the original Surface Go, the **Surface Go 2** does not require any special kernel such as the _Surface Kernel_ to work almost perfectly on a modern Linux distribution (tested on Manjaro Linux 20.0.1 GNOME Edition with the stock 5.6.x kernel).
Apart from the cameras, almost every device on the system works out of the box and only a few devices require minimal efforts to get up and running.

Nevertheless, the device does have a few quirks probably made on purpose by Microsoft in order to make the installation of a Linux distribution less straightforward than it ought to be. The quirks are essentially related to the boot manager and are the same as on the original Surface Go.

I recommend installing Linux alongside Windows, which makes it easier to install firmware updates on the device and configure some hardware devices such as the LTE modem.

### Installing Linux alongside Windows

#### Disable Fast Startup
In Windows, disable "Fast startup" in the _Power options_ > _Choose what the power buttons do_

#### Shrink Windows partition
Resize the Windows partition in _Disk Management_ to make room for Linux. Attempting to resize the Windows partition in Linux with partitioning tools such as _GParted_ or _GNOME Disks_ may break your Windows installation. You have been warned!

#### Disable Bitlocker
In Windows, open Start Menu > type Manage BitLocker in the search box. Alternatively, open Control Panel > System and Security > BitLocker Drive Encryption.

Click Turn off Bitlocker. This can take a while.

#### Disable Secure Boot & Set boot device order
Power on the device while holding down the _VOLUME UP_ button to access the system's UEFI BIOS and disable _Secure Boot_ in the _Security_ tab. In the _Boot configuration_ tab, configure the boot device order to have "USB Storage" on top of the list and make sure "Enable Boot from USB Devices" is enabled.

#### Install a Linux distribution
To install a Linux distribution on the Surface Go 2, connect the USB installation media to the USB-C port and power on the device while holding down the _VOLUME DOWN_ button. This displays a Boot Menu which should include your USB installation media.

Some distributions' USB installation media won't appear in the Boot Menu of the Surface Go 2. In this case, boot into Windows, then hold down the _SHIFT_ key while clicking on _Restart_ in the Start Menu. This brings up a few options, among them the option to "Use a device". Clicking on this option should present all bootable devices on your system and one of them should be your Linux distribution's USB installation media. [Some users report this not working the first time, a common fix is to keep on trying again until it does work] 

Keep in mind that the boot loader of the USB installation media is not necessarily named after the distribution. Ubuntu's boot loader is usually called "Linpus Lite", for instance.

Now select the boot loader of your distribution to reboot and proceed with the installation as usual.

### Dual-Booting Linux and Windows
Like the original Surface Go, the Surface Go 2 will probably not boot from _GRUB_ or _rEFInd_ after installing a Linux distribution alongside Windows 10 and your new Linux installation will not appear in the device's Boot Menu.

To fix this, boot into Windows and restart while holding down the _SHIFT_ key as explained above and select "Use a device" to reboot into your new Linux installation.

Open a terminal and use the `efibootmgr --bootorder` option to alter the boot order and set your boot manager (_GRUB_, systemd-boot, _rEFInd_, etc.) as the first boot option. So if `efibootmgr` shows an output such as this:

    BootCurrent: 0003
    Timeout: 0 seconds
    BootOrder: 0003,0000,0001,2001,2002
    Boot0000* rEFInd Boot Manager
    Boot0001* Manjaro
    Boot0003* Windows Boot Manager
    Boot2001* EFI USB Device
    Boot2002* EFI Network

you would enter `sudo efibootmgr --bootorder 0000,0001,0003,2001,2002` to tell the system to use the `rEFInd Boot Manager` first in the boot order.

#### Disabling the Windows bootloader
On any normal computer, the system would now boot the `rEFInd Boot Manager` on the next boot. But this is not the case with the Surface Go 2, where the `Windows Boot Manager` will force itself back to the top of the boot order.

There is an easy workaround, though: **disable** the `Windows Boot Manager` with the `efibootmgr --inactive` option:

`sudo efibootmgr --inactive --bootnum 0003` or `sudo efibootmgr -Ab 0003`  

If you are using version 18 of `efibootmgr`, see `efibootmgr --version`, you will receive the following error:
```
efibootmgr: Boot entry 3 not found
Could not set active state for Boot0003: No such file or directory
```
If so, either install version 17 of `efibootmgr` or build it from source at or after commit [3eac27c](https://github.com/rhboot/efibootmgr/commit/3eac27c5fccf93d2d6e634d6fe2a76d06708ec6e). See [#186](https://github.com/rhboot/efibootmgr/issues/186).

#### Booting into Windows
Both _GRUB_ and _rEFInd_ will auto-detect any Windows 10 installation and add it as a boot option in their boot menu, so you may still boot into Windows when you want or need to.

### WiFi
The Surface Go 2 comes with the _Intel WiFi 6 AX200 series_ adapter, which works out of the box on recent kernels.

### Accelerometers, light sensors, compass and automatic screen rotation

> [!NOTE]
> Surface Go 2 for Business (SKU 1927, LTE/e-SIM/NFC) does not include the accelerometer sensor.

If you wish to enable your system's ambient light sensors, accelerometers and compass and have the screen rotate automatically, install the `iio-sensor-proxy` package through your distribution's package manager.

### Suspend (S3 Sleep) / Modern Standby (S0iX)
_Suspend_ (S3 Sleep) and _Modern Standby_ (S0iX) are both available on the Surface Go 2. _Suspend_ consumes less battery than _Modern Standby_, but takes slightly longer to resume from standby. _Modern Standby_ resumes almost immediately when opening the Type Cover, whereas _Suspend_ needs the power button to be pressed to resume from standby.

To check which standby mode is currently active on your system:

`# cat /sys/power/mem_sleep`

The system returns:

`[s2idle] deep`

The Surface Go 2 defaults to `s2idle`, which means _Modern Standby_. If you'd prefer your system to _Suspend_ and consume less battery during standby, add `mem_sleep_default=deep` to your kernel parameters.

As of kernel 5.6.15, _Suspend_ seems to be broken, with the system getting stuck at the Surface Logo on resume from standby. ~~A possible, atm unverified fix is to add `resume=pci` to the kernel parameters.~~ [Update 2021-02-05: There is no evidence that the kernel does or ever did support a "resume=pci" parameter. Not sure what this workaround was intended to be, but this definitely does _not_ work.]

If you are seeing a significant power-draw during s2idle/_Modern Standby_, your S2GO may not be entering S0ix sleep state due to some PCIe devices not sleeping. (The CPU/"package" may enter the S0ix state, but the rest of the "platform" doesn't.) In my case, debugging revealed that the device held in power gating status was the Micro-SD card controller. Disabling the Micro-SD card slot in the EFI Setup allows the S2GO to properly enter full platform S0ix state and consume significantly less power during s2idle sleep, so if you don't need the Micro-SD slot, this may be an option for you rather than waiting for "deep" sleep mode to be fixed. [ref: https://01.org/blogs/qwang59/2020/linux-s0ix-troubleshooting]

### Enabling the LTE modem
The LTE version of the Surface Go 2 features the same _Qualcomm Snapdragon X16_ modem as the Surface Pro 2017 with LTE and the original Surface Go with LTE. The following thread is dedicated to enabling the LTE modem of those systems on Linux:

[LTE / 4G / mobile support](https://github.com/jakeday/linux-surface/issues/306)

The LTE modem shows up on the USB bus, but it isn't available in GNOME's Modem Manager, for instance. According to the above thread, there seems to be an issue with the buffer size not being set correctly on boot. However, the modem is showing up and working fine after forcing the cdc_ncm driver to set the buffer sizes manually.

First, create a new file with the following content. Let's call the file `lte_modem_fix.sh`:

    #!/bin/bash

    echo 16383 | sudo tee /sys/bus/usb/devices/2-3/2-3:1.0/net/wwp0s20f0u3/cdc_ncm/rx_max
    echo 16383 | sudo tee /sys/bus/usb/devices/2-3/2-3:1.0/net/wwp0s20f0u3/cdc_ncm/tx_max

    echo 16384 | sudo tee /sys/bus/usb/devices/2-3/2-3:1.0/net/wwp0s20f0u3/cdc_ncm/rx_max
    echo 16384 | sudo tee /sys/bus/usb/devices/2-3/2-3:1.0/net/wwp0s20f0u3/cdc_ncm/tx_max

    systemctl restart ModemManager

Then run the script with `sudo bash lte_modem_fix.sh`. The modem should now show up in ModemManager under "Mobile Broadband", ready to be configured for your carrier.

If the script throws a `No such file or directory` error, check your modem's interface name with `ip a` and your USB device ID with `lsusb -t`. Look for a device with class "Communications". Then adapt the above script accordingly.

If the script contains the correct interface name and USB device ID for your modem, but the modem is still not showing up in ModemManager, then reboot into Windows 10 and make sure that the LTE modem is configured to use your SIM card and not the eSIM. Then reboot into Linux and run the above script again.

Once your script is working, have it run on system startup through a startup script, a rc.local file or a systemd service, depending on your Linux distribution.

### Post install - Scroll Speed Fix
A common issue is that the scroll from the Surface Go Typecover touchpad is too fast / too sensitive. 
Specifically for the Surface Go2, a simple fix is to directly adjust the xinput props.
Step-by-Step: 

1. On a terminal, type `xinput` to list the devices and note the id number of the touchpad. On the example below, id = 11

```bash
 xinput
⎡ Virtual core pointer                    	id=2	[master pointer  (3)]
⎜   ↳ Virtual core XTEST pointer              	id=4	[slave  pointer  (2)]
⎜   ↳ Microsoft Surface Type Cover Consumer Control	id=9	[slave  pointer  (2)]
⎜   ↳ Microsoft Surface Type Cover Mouse      	id=10	[slave  pointer  (2)]
⎜   ↳ Microsoft Surface Type Cover Touchpad   	id=11	[slave  pointer  (2)]
⎜   ↳ ELAN9038:00 04F3:2A1C                   	id=12	[slave  pointer  (2)]
⎣ Virtual core keyboard                   	id=3	[master keyboard (2)]
    ↳ Virtual core XTEST keyboard             	id=5	[slave  keyboard (3)]
    ↳ Video Bus                               	id=6	[slave  keyboard (3)]
    ↳ Power Button                            	id=7	[slave  keyboard (3)]
    ↳ Microsoft Surface Type Cover            	id=8	[slave  keyboard (3)]
    ↳ ELAN9038:00 04F3:2A1C Stylus            	id=13	[slave  keyboard (3)]
    ↳ Intel HID events                        	id=14	[slave  keyboard (3)]
    ↳ Intel HID 5 button array                	id=15	[slave  keyboard (3)]
    ↳ AT Translated Set 2 keyboard            	id=16	[slave  keyboard (3)]
    ↳ Microsoft Surface Type Cover Consumer Control	id=17	[slave  keyboard (3)]

```

2. Now run `xinput list-props 11` (be sure to replace 11 by your id number) to list all of the properties for this device.
One of the output lines should read  "libinput Scrolling Pixel Distance (346): xx" where xx is a value between 10 and 50. 
Note that in this property, 10 = fastest and 50 = slowest. The number between parenthesis (in this example 346) is the property id. 

3. Modify this property by running: `xinput set-prop 11 346 50` (in this example, device 11, property 346, set value to: 50 (slowest) )  
Experiment with a value that works for you.

4. If this works, now it still has to be made permanent, or else you need to repeat this fix on every boot. 
A simple workaround is to create an scroll-fix.sh file, with this command inside: `xinput setp-prop {device-id}{prop-id}{your-value}`, make it executable and add it to the starting apps of your system.

### Post install fix : Ubuntu Based Distros - Firefox touch scroll selecting text instead of scrolling
As seen here: [Ask Ubuntu](https://askubuntu.com/questions/978226/how-to-make-touch-screen-scrolling-work-in-firefox-quantum)

You need to launch Firefox with a xinput tweak, which can be made permanent by running the following command: 

`sudo sed -i "s|Exec=|Exec=env MOZ_USE_XINPUT2=1 |g" /usr/share/applications/firefox.desktop`


