## Hardware support summary

**Hardware**      |**Upstream**       |**`linux-surface`**|**Notes**
:----------------:|:-----------------:|:-----------------:|:-------:
Display | <abbr title="Working">✓</abbr> | ✓
[Touchscreen](#touchscreen-and-surface-pen) | <abbr title="Working with Issues">⚠</abbr> | ⚠ | Issue [#2236](https://github.com/linux-surface/linux-surface/issues/2236) open
[Surface Pen](#touchscreen-and-surface-pen) | ✓ | ✓
[Xbox wireless](#xbox-wireless) | <abbr title="Not Working">×</abbr> | × | [`xone`](https://github.com/dlundqvist/xone) issue [#221](https://github.com/dlundqvist/xone/issues/221) open
Wi-Fi | ✓ | ✓
Ethernet | ✓ | ✓
Bluetooth | ✓ | ✓
[Speakers](#sound) | × | × | Issue [#2245](https://github.com/linux-surface/linux-surface/issues/2245) open
[Headphone jack](#sound) | ✓ | ✓
[Microphone](#sound) | ✓ | ✓
Buttons | ✓ | ✓
SD card reader | ✓ | ✓
[Suspend](#suspend-and-hibernate) | × | × | Issue [#2238](https://github.com/linux-surface/linux-surface/issues/2238) open
[Hibernate](#hibernate) | ✓ | ✓
[S0ix](#suspend-and-hibernate) | × | × | Issue [#2238](https://github.com/linux-surface/linux-surface/issues/2238) open
[Sensors](#sensors) | × | × | Issue [#2246](https://github.com/linux-surface/linux-surface/issues/2246) open
[Performance modes](#performance-modes) | ⚠ | ⚠ | Issue [#2247](https://github.com/linux-surface/linux-surface/issues/2247) open
[Dedicated GPU](#dedicated-gpu) | ⚠ | ⚠ | Issue [#2235](https://github.com/linux-surface/linux-surface/issues/2235) open
[Cameras](#cameras) | ✓ | ✓ | Poor image quality

## Touchscreen and Surface Pen

_Further Information: [#2236 - Touch Input Stops Working After Pen Usage](https://github.com/linux-surface/linux-surface/issues/2236)_

The PixelSense display accepts touch input with fingers and with a Surface Pen. Installing `iptsd` or `libwacom-surface` is unnecessary. Surface Pen input supports pressure sensitivity and tilt recognition on both Wayland and X11 when tested on [SevenPens Tablet Tester Basic](https://thesevenpens.github.io/WebTabletTesterBasic/), [Krita](https://krita.org/), and [Gimp](https://www.gimp.org/).

Touching the Surface Pen to the screen will cause subsequent finger touch input to stop working. Finger touch inputs will resume working after a system restart or after [powering off and powering on the Surface Touch Device](https://github.com/linux-surface/linux-surface/issues/2236#issuecomment-5519843887).

On Wayland sessions with the proprietary NVIDIA driver installed, ensure that pen and touch input utilizes all displays instead of only one display as the PixelSense display is recognized as two display despite overridden EDIDs. This will enable touch input to register at the correct positions of the PixelSense display, so long as an external monitor is not attached. Sessions that can map touch and pen input to a region instead of a display, like [Sway](https://man.archlinux.org/man/sway-input.5.en#MAPPING_CONFIGURATION), can utilize external monitors while only utilizing the PixelSense display for touch and pen input. X11 sessions with the proprietary NVIDIA driver installed and the custom EDIDs described above will register inputs at the correct positions after overriding the built-in display EDIDs without further configuration.

Wayland sessions allow configuring the touchscreen and pen through a desktop environment's system settings app. X11 sessions do not present configurable options, at least not in Cinnamon's System Settings. `xsetwacom` allows configuration of the stylus, eraser, and pad.

## Xbox wireless

[xone](https://github.com/dlundqvist/xone) provides a kernel driver for Xbox One and Xbox Series X|S accessories. However the driver does not recognize the Xbox wireless radio built into the Surface Studio 1.

## Sound

_Further Information: [#2245 - Built-In Speaker Array Inoperative](https://github.com/linux-surface/linux-surface/issues/2245)_

The built-in speakers do not work. The built-in microphone works. Headsets plugged into the headphone jack work for output and input. External sound devices (like a PS Link Adapter with a Playstation Pulse Elite Headset) work for output and input.

## Suspend and hibernate

_Further Information: [#2238 - System Improperly Suspends/Wakes](https://github.com/linux-surface/linux-surface/issues/2238)_

The system will not properly suspend. The system appears to be using Modern Standby/S0ix and S3 deep sleep is unavailable. Additionally, a Marvell 88W8897 powers Wi-Fi and Bluetooth on this machine, which according to the Wiki [has quirks](https://github.com/linux-surface/linux-surface/wiki/Marvell-88W8897-quirks) which may be affecting suspend.

### Hibernate

Hibernation works properly when a swap partition or swap file is available with a size equal to or greater than the system's RAM. Additionally, **Secure Boot must be disabled**. The kernel enters lockdown mode when Secure Boot is enabled which prevents the system from writing the contents of memory to a swap file.

**Note:** The module code below and commands to modify SELinux to properly hibernate were generated via AI. While it did successfully enable hibernation, please review the module code and commands.

On Fedora 44, SELinux policy prevents `systemd-logind` and `systemd-sleep` from writing to the swap file to begin hibernation. Allowing the policy to hibernate required setting a `swapfile_t` context for the swap directory and the swap file, and installing a custom policy module to allow `systemd-logind` and `systemd-sleep` to access the swap file.

Create `hibernation_fix.te`:
```sepolicy
module hibernation_fix 1.0;

require {
  type swapfile_t;
  type systemd_sleep_t;
  type systemd_logind_t;
  class file { open read write getattr };
  class dir { search open read getattr };
}

# Allow systemd-logind to check the swap directory and file status
allow systemd_logind_t swapfile_t:dir { search open read getattr };
allow systemd_logind_t swapfile_t:file { open read getattr };

# Allow systemd-sleep to write system memory into the swapfile
allow systemd_sleep_t swapfile_t:dir { search open read getattr };
allow systemd_sleep_t swapfile_t:file { open read write getattr };
```
Run these commands to allow `systemd-logind` and `systemd-sleep` to write to the swap file:
```bash
sudo semanage fcontext -a -t swapfile_t '/swap(/.*)?'
sudo restorecon -v /swap
sudo semanage fcontext -a -t swapfile_t '/swap/swapfile'
sudo restorecon -v /swap/swapfile
checkmodule -M -m -o hibernation_fix.mod hibernation_fix.te
semodule_package -o hibernation_fix.pp -m hibernation_fix.mod
sudo semodule -i hibernation_fix.pp
```

## Sensors

_Further Information: [#2246 - Accelerometer/Gyroscope/Magnetometer/ALS Inoperative](https://github.com/linux-surface/linux-surface/issues/2246)_

The system's accelerometer, gyroscope, magnetometer, and ambient light sensor are unrecognized.

## Performance modes

_Further Information: [#2247 - Surface Aggregator Module Inoperative](https://github.com/linux-surface/linux-surface/issues/2247)_

The Surface Studio 1's Surface Aggregator Module appears unavailable. After manually loading `surface_aggregator` module, no entries are available in `/dev/surface` and `/sys/bus/surface_aggregator/devices`. 

### CPU frequency scaling

`intel_pstate` manages the CPU frequency scaling. Performance modes can be set through `tuned`, which successfully changes clock speeds based on mode chosen.

### Thermal zones

Eight thermal zones are available in `/sys/class/thermal/`. Six of these devices are of type `acpitz`, one device is `pch_skylake`, and the last device is `x86_pkg_temp`. One each of the `acpitz` devices closely match current temperatures of `x86_pkg_temp` and the GPU temperature reported by `nvidia_smi`.

### Cooling devices

Twelve cooling devices are available in `/sys/class/thermal/`. Eight of these devices are for `Processor`. Two of these devices are for `PCIe_Port_Link_Speed_0000:00:01.0` and `PCIe_Port_Link_Speed_0000:00:1c.0`. `TCC Offset` and `intel_powerclamp` are also available.

Fan speeds appear to be uncontrollable (that is, no `pwmX_enable` or `pwmX` in any `/sys/class/hwmon` entries). Built-in fan curves, if any, on the hardware will be used.

### ACPI temperature relationship tables / DPTF tables

No ACPI temperature relationship table appears available for `thermald` to create an automatic configuration. No valid Intel Dynamic Platform and Thermal Framework tables could be extracted using `dptfxtract` on the upstream kernel.

## Dedicated GPU

_Further Information: [#2235 - NVIDIA GTX 980M Problems](https://github.com/linux-surface/linux-surface/issues/2235)_

The GPU will only work when using the proprietary `nvidia` driver. `nouveau` will not drive the PixelSense display. Screen tearing/distortion/artifacts may occur when using the `nvidia` driver and this behavior is inconsistent. Disable graphical boot screens to reduce the likelihood of screen tearing/distortion/artifacts.

### System and driver installation

The PixelSense display will not work if a Linux installer is booted and attempts to use the open source `nouveau` drivers. If this happens, boot your installer using a basic graphics mode to use software rendering, or use an external monitor plugged in to the Mini DisplayPort. Note that using the `nouveau` driver is very slow by default: the driver cannot automatically re-clock the Surface Studio 1's GTX 980M.

Once your distribution is installed, you can install the proprietary `nvidia` driver to enable the dedicated GPU. The latest version of drivers that support the Maxwell architecture is version 580, and RPM Fusion provides instructions to [install legacy GTX 800/900/10 drivers](https://rpmfusion.org/Howto/NVIDIA) if you are running Fedora. See the documentation of your distro of choice to install this driver if you are not running Fedora.

### Wrong EDID information

The Surface Studio does not report a proper EDID DisplayID Extension Block with Tiled Display Topology data to the running system for the PixelSense display when using the `nvidia` driver. You can copy the respective EDIDs from `/sys/class/drm/card1-eDP-1/edid` and `/sys/class/drm/card1-eDP-2/edid`, add DisplayID 1.3 Extension Block/Tiled Display Topology Data Block information using a tool like [Custom Resolution Utility (CRU)](https://www.monitortests.com/forum/Thread-Custom-Resolution-Utility-CRU) in a Windows install or through `wine`, copy the modified EDIDs to `/lib/firmware/edid/`, and attempt to override the EDID information through the kernel boot parameter `drm.edid_firmware=eDP-1:edid/surface-left.bin,eDP-2:edid/surface-right.bin`.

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

## Cameras

The front camera works. However, the image quality is poor and is darker than it should be. Camera-specific tuning is certainly needed. Additionally, running `qcam` reports `qt.gui.imageio.jpeg: Corrupt JPEG data: 407 extraneous bytes before marker 0xd9.` The size of the extraneous bytes range from 402-409.

The IR camera also works. Output needs to be rotated 90 degrees anti-clockwise (to the left).