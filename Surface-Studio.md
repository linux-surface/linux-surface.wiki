I've set up Fedora Workstation 43 on my Surface Studio 1.

Of the features I've tested, the only one not working is the audio speakers and the GPU.  Software rendering is all that works for the display.

Anyone know how to get the speaker and GPU working on this model?

None of the working features required linux-surface.  I installed linux-surface and they still work but the speaker and GPU still isn't working.

Hardware  	SS1 (original Surface Studio, not Surface Laptop Studio)
Keyboard 	✓ 
Touchpad 	N/A 
Tablet Mode 	? 
Touchscreen 	✓
Pen 	    	✓
WiFi 	 	✓
Bluetooth 	✓
Speakers 	❌
Headphone jack  ✓
Buttons 	✓    //volume up/down buttons and power button which activates sleep as currently configured
SD Card Reader 	?
Suspend 	✓
Hibernate 	?
S0ix ³ 	 	N/A
Sensors 	N/A?
Battery Status 	N/A
Performance Modes ?
Dedicated GPU 	❌
Clipboard Detachment 	N/A
Cameras 	✓

## Enable dedicated GPU

Installation will hang if a Linux installer is booted and attempts to use the open source `nouveau` drivers as of Fedora 44. Consequently, software rendering will be required to install the system using GUI tools.

Once installed, you can install the official NVIDIA drivers to enable the dedicated GPU. The latest version of drivers that support the Maxwell architecture is version 580, and RPM Fusion provides instructions to [install legacy GTX 800/900/10 drivers](https://rpmfusion.org/Howto/NVIDIA). See the documentation of your distro of choice to install this driver if you are not running Fedora.

### Screen Tearing

Fedora Workstation 44 and any desktop environment spins using the offical NVIDIA drivers cause the built-in screen to tear unless the kernel is booted with the `nomodeset plymouth.enable=0` boot parameters. Note that adding these parameters will disable the graphical boot screen. Set these parameters for booting all installed kernels on your Fedora install using `grubby`:
```
sudo grubby --update-kernel=ALL --args='nomodeset plymouth.enable=0'
```

### Wrong EDID information

The Surface Studio does not report a proper EDID DisplayID Extension Block with Tiled Display Topology data to the running system. You can copy the respective EDIDs from `/sys/class/drm/card1-eDP-1/edid` and `/sys/class/drm/card1-eDP-2/edid`, add DisplayID 1.3 Extension Block/Tiled Display Topology Data Block information using a tool like [Custom Resolution Utility (CRU)](https://www.monitortests.com/forum/Thread-Custom-Resolution-Utility-CRU) in a Windows install or through `wine`, copy the modified EDIDs to `/lib/firmware/edid/`, and attempt to override the EDID information through the kernel boot parameter `drm.edid_firmware=eDP-1:edid/surface-left.bin,eDP-2:edid/surface-right.bin`.

Despite the EDID overrides, the kernel will not expose a `tile` interface in `/sys/class/drm/` for the built-in display. I am hoping this may be user error and hope others might have some input on this issue.

### Wayland

Because no `tile` interface is available in `/sys/class/drm/` after adding the EDID overrides, Wayland systems will treat the 4500 × 3000 resolution monitor as two separate 2250 × 3000 displays. You are able to configure the two displays to be next to each other, and in theory should be able to set the touchscreen and tablet area to use the entire length and width of the combined displays.

### X11

The same results will happen as described in Wayland above when running X11. However, the official NVIDIA drivers can properly use modified EDIDs through a drop-in configuration file in `/etc/X11/xorg.conf.d`:
```
Section "Device"
     Identifier     "NVIDIA GTX 980M"
     Driver         "nvidia"
     Option         "CustomEDID" "DP-0:/lib/firmware/edid/surface-left.bin; DP-1:/lib/firmware/edid/surface-right.bin"
EndSection
```
Adding this drop-in configuration will cause the NVIDIA driver to recognize the two displays as two tiles in the same physical display, and X11 desktop environments like Cinnamon in the Fedora 44 Cinnamon Spin will properly recognize the screen as one big display.