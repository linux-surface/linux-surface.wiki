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

## Dedicated GPU

Installation will hang if a Linux installer is booted and attempts to use the open source `nouveau` drivers on Fedora 43 and 44. Software rendering will be required to install Fedora graphically.

Once installed, you can install the official NVIDIA drivers to enable the dedicated GPU. The latest version of drivers that support the Maxwell architecture is version 580, and RPM Fusion provides instructions to [install legacy GTX 800/900/10 drivers](https://rpmfusion.org/Howto/NVIDIA). See the documentation of your distro of choice to install this driver if you are not running Fedora.

### Screen Tearing

Fedora Workstation 44 and any desktop environment spins using the offical NVIDIA drivers cause the built-in screen to tear unless the kernel is booted with the `nomodeset plymouth.enable=0` boot parameters. Note that adding these parameters will disable the graphical boot screen. Set these parameters for booting all installed kernels on your Fedora install using `grubby`:
```
sudo grubby --update-kernel=ALL --args='nomodeset plymouth.enable=0'
```

### Wrong EDID information

The Surface Studio does not report a proper EDID DisplayID Extension Block with Tiled Display Topology data to the running system. You can copy the respective EDIDs from `/sys/class/drm/card1-eDP-1/edid` and `/sys/class/drm/card1-eDP-2/edid`, add DisplayID 1.3 Extension Block/Tiled Display Topology Data Block information using a tool like [Custom Resolution Utility (CRU)](https://www.monitortests.com/forum/Thread-Custom-Resolution-Utility-CRU) in a Windows install or through `wine`, copy the modified EDIDs to `/lib/firmware/edid/`, and attempt to override the EDID information through the kernel boot parameter `drm.edid_firmware=eDP-1:edid/surface-left.bin,eDP-2:edid/surface-right.bin`.

### Wayland

Despite overriding the EDID using the `drm.edid_firmware` kernel boot parameter, Wayland sessions using the official NVIDIA driver will continue to treat the 4500 × 3000 resolution monitor as two separate 2250 × 3000 displays.

### X11

The same results will happen as described in Wayland above when running X11 with the official NVIDIA drivers. However, the official NVIDIA drivers can properly use modified EDIDs through a drop-in configuration file in `/etc/X11/xorg.conf.d`:
```
Section "Device"
     Identifier     "NVIDIA GTX 980M"
     Driver         "nvidia"
     Option         "CustomEDID" "DP-0:/lib/firmware/edid/surface-left.bin; DP-1:/lib/firmware/edid/surface-right.bin"
EndSection
```
Adding this drop-in configuration will cause the NVIDIA driver to recognize the two displays as two tiles in the same physical display, and X11 desktop environments like Cinnamon in the Fedora 44 Cinnamon Spin will properly recognize the screen as one big display.

## Suspend

Out of the box with or without the `linux-surface` kernel with official NVIDIA drivers installed, the system will not properly wake from suspend.

## Touchscreen and Surface Pen

The built-in display accepts touch input with fingers and with a Surface Pen. Surface Pen input supports pressure sensitivity and tilt recognition on both Wayland and X11 when tested on [SevenPens Tablet Tester Basic](https://thesevenpens.github.io/WebTabletTesterBasic/). However, out of the box with or without the `linux-surface` kernel, touching the Surface Pen to the screen will cause subsequent finger touch input to stop working.

On Wayland sessions with the official NVIDIA driver installed, ensure that pen and touch input utilizes all screens instead of only one screen as the built-in display is recognized as two monitors despite overridden EDIDs. This will enable touch input to register at the correct positions of the monitor, so long as an additional external monitor is not attached. X11 sessions with the official NVIDIA driver installed will register inputs at the correct positions after overriding the built-in display EDIDs.

Wayland sessions allow configuring the touchscreen and pen through a desktop environment's system settings app (like KDE or Gnome's System Settings). X11 sessions do not present configurable options, at least not in Cinnamon's System Settings.

## Sound

The built-in speaker does not work out of the box and I haven't tested the microphone. Alternate sound devices (like a PS Link Adapter with a Playstation Pulse Elite Headset) work.