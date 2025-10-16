# Surface Pro 3

## Touchscreen
Since 4.8 kernel, released in October 2016, the touchscreen in Surface Pro 3 is supported. Font: [Softpedia](https://news.softpedia.com/news/linux-kernel-4-8-officially-released-merged-window-for-kernel-4-9-now-open-508873.shtml).

## Cameras
Front and back camera are working. 

## Wi-Fi and BlueTooth
In some Linux distros, like Arch/Manjaro,  you probably will need to (re)install firmware_marvell to get the Wi-Fi and BlueTooth working.

```
sudo pacman -S linux-firmware-marvell 
```
## Stylus Pen
Tested the cheap rechargeable "Stylus Pen" MPP 2.0 bought in AliExpress and it works even with touchscreen disabled.

## Other features
- **Auto rotation** is working in Gnome when the external keyboard is not attached or is not completely attached (keyboard connected, but only in the connectors, not in the screen).
- **Environment brightness** sensor and auto screen brightness control is working.
- **Screen off** (or **suspend**?) when the keyboard case is closed: working
- Advanced **gestures**:
		- To improve the gestures up to 5 fingers, like in this [video](https://www.youtube-nocookie.com/embed/ckpyTz88pfE), try installing [gestures](https://github.com/natask/gestures).


## Issues
### Overheating and Battery life
To see ([a heat map of Surface Pro 3](https://www.surfaceforums.net/threads/thermal-imaging-map-of-i7-based-surface-pro-3.10085/)) while installing Microsoft Office.
To prevent overheating install:
- install and configure [thermald](https://github.com/linux-surface/linux-surface/tree/master/contrib/thermald). Thermald is a  daemon "used to prevent the overheating of Intel CPUs. This daemon proactively controls thermal parameters using P-states, T-states, and the Intel power clamp driver" ([font](https://wiki.archlinux.org/title/CPU_frequency_scaling)). I used the thermald config file available to [Surface Book 2](while installing Office), but it not seem to work in Surface Pro 3. So, as expected, some fine adjustment will have to be done in this config file.
- install cpupower and (optionally [cpupowergui](https://github.com/vagnum08/cpupower-gui)) . Set it to "Powersave" or "Conservative" if you want less battery consumption (but also less performance)
<!-- `GRUB_CMDLINE_LINUX_DEFAULT` and add `intel_pstate=enable` in /etc/default/grub (edit it as sudo) -->



## Tested Distros
- Pop!\_OS 22.04: 
		- looks like everything is working out of the box (not tested extensively).
- Manjaro 23.0.4:
		- the bluetooth and Wifi does not work out of the box. (re)install marvell firmware to get it working (see above)
- Linux Mint 22.2:
		- Everything works out of the box. You just need to also change some settings to get the brightness toggle buttons on the bluetooth keyboard.

## RAM usage
Amount of RAM usage at start 
- Windows 10: 3,7Gb 
- Pop!\_Os: 1.52 GB
- Manjaro:
   - KDE: 732 MB
   - GNOME): 749 Mb 
   - (But after installing the required packages, there is an increase in RAM consumption) 


## Useful Links

- Reddit [GUIDE Installing Manjaro on Surface Pro 3](https://www.reddit.com/r/surfacepro3/comments/hgctkg/guide_installing_manjaro_on_surface_pro_3/)
- YouTube [How to Install Linux on a Surface Pro 3](https://www.youtube.com/watch?v=6cbpr6U77u0), from the channel "Eevnos Linux" using Pop!\_OS
