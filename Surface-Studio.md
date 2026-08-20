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

_Further Information: [#2235 - NVIDIA GTX 980M Problems](https://github.com/linux-surface/linux-surface/issues/2235)_

The PixelSense display will not work if a Linux installer is booted and attempts to use the open source `nouveau` drivers. If this happens, boot your installer using a basic graphics mode to use software rendering, or use an external monitor plugged in to the Mini DisplayPort. Note that using the `nouveau` driver is very slow by default: the driver cannot automatically re-clock the Surface Studio 1's GTX 980M.

Once your distribution is installed, you can install the proprietary NVIDIA driver to enable the dedicated GPU. The latest version of drivers that support the Maxwell architecture is version 580, and RPM Fusion provides instructions to [install legacy GTX 800/900/10 drivers](https://rpmfusion.org/Howto/NVIDIA) if you are running Fedora. See the documentation of your distro of choice to install this driver if you are not running Fedora.

### Wrong EDID information

The Surface Studio does not report a proper EDID DisplayID Extension Block with Tiled Display Topology data to the running system for the PixelSense display. You can copy the respective EDIDs from `/sys/class/drm/card1-eDP-1/edid` and `/sys/class/drm/card1-eDP-2/edid`, add DisplayID 1.3 Extension Block/Tiled Display Topology Data Block information using a tool like [Custom Resolution Utility (CRU)](https://www.monitortests.com/forum/Thread-Custom-Resolution-Utility-CRU) in a Windows install or through `wine`, copy the modified EDIDs to `/lib/firmware/edid/`, and attempt to override the EDID information through the kernel boot parameter `drm.edid_firmware=eDP-1:edid/surface-left.bin,eDP-2:edid/surface-right.bin`.

### Screen tearing

Using the proprietary NVIDIA driver may cause the PixelSense display to tear or distort once the boot switches to NVIDIA's framebuffer device or switches to Wayland. This behavior is inconsistent. You may need to modify settings on your distro's graphical boot, or disable graphical boot altogether, to prevent this from happening or reduce its occurrence. Other settings, like step-down fractional scaling on X11 or ICC color management on Wayland, may additionally cause the PixelSense display to tear or distort.

### Wayland

Despite overriding the EDID using the `drm.edid_firmware` kernel boot parameter, Wayland sessions using the proprietary NVIDIA driver will continue to treat the 4500 × 3000 resolution monitor as two separate 2250 × 3000 displays. Use your preferred desktop environment's display settings to snap the screens together. Note that they will still be treated as two different displays so fullscreen applications and window management like maximizing or snapping may not work as intended or desired.

### X11

The proprietary NVIDIA driver can use modified EDIDs through a drop-in configuration file in `/etc/X11/xorg.conf.d`:
```
Section "Device"
     Identifier     "NVIDIA GTX 980M"
     Driver         "nvidia"
     Option         "CustomEDID" "DP-0:/lib/firmware/edid/surface-left.bin; DP-1:/lib/firmware/edid/surface-right.bin"
EndSection
```
Adding this drop-in configuration will cause the proprietary NVIDIA driver to recognize the two displays as two tiles in the same physical display.

## Suspend/Hibernate

_Further Information: [#2238 - System Improperly Suspends/Wakes](https://github.com/linux-surface/linux-surface/issues/2238)_

The system will not properly suspend. Hibernation was not tested. The system appears to be using Modern Standby/S0ix and S3 deep sleep is unavailable.

## Touchscreen and Surface Pen

_Further Information: [#2236 - Touch Input Stops Working After Pen Usage](https://github.com/linux-surface/linux-surface/issues/2236)_

The built-in display accepts touch input with fingers and with a Surface Pen. Surface Pen input supports pressure sensitivity and tilt recognition on both Wayland and X11 when tested on [SevenPens Tablet Tester Basic](https://thesevenpens.github.io/WebTabletTesterBasic/), [Krita](https://krita.org/), and [Gimp](https://www.gimp.org/). However, touching the Surface Pen to the screen will cause subsequent finger touch input to stop working.

On Wayland sessions with the proprietary NVIDIA driver installed, ensure that pen and touch input utilizes all screens instead of only one screen as the built-in display is recognized as two monitors despite overridden EDIDs. This will enable touch input to register at the correct positions of the monitor, so long as an additional external monitor is not attached. Sessions that can map touch and pen input to a region instead of a screen, like [Sway](https://man.archlinux.org/man/sway-input.5.en#MAPPING_CONFIGURATION), can utilize external monitors while only utilizing the PixelSense screen for touch and pen input. X11 sessions with the proprietary NVIDIA driver installed and the custom EDIDs described above will register inputs at the correct positions after overriding the built-in display EDIDs without further configuration.

Wayland sessions allow configuring the touchscreen and pen through a desktop environment's system settings app. X11 sessions do not present configurable options, at least not in Cinnamon's System Settings. `xsetwacom` allows configuration of the stylus, eraser, and pad.

## Sound

The built-in speaker does not work out of the box and I haven't tested the microphone. Alternate sound devices (like a PS Link Adapter with a Playstation Pulse Elite Headset) work.

## Cameras

The front camera and the front IR camera both work on vanilla Fedora kernels. However, the image quality from the camera is darker than it should be. Additionally, running `qcam` reports "qt.gui.imageio.jpeg: Corrupt JPEG data: 407 extraneous bytes before marker 0xd9." The size of the extraneous bytes range from 402-409.