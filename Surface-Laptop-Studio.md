## Touchpad Cursor does not move 

_Note: You don't have to do this, if the problem is not occured (perhaps you're using a newer version of libinput)_

Currently, the touchpad of the Surface Laptop Studio requires a quirk to work properly.

By default, libinput detects all touches as palms due to the default pressure thresholds for palm detection being off.

To fix this, you need to add the following quirk / hwdb entry to `/etc/libinput/local-overrides.quirks` (create that file and directory if it doesn't exist):

```
[Microsoft Surface Laptop Studio Touchpad]
MatchVendor=0x045E
MatchProduct=0x09AF
MatchUdevType=touchpad
AttrPressureRange=25:10
AttrPalmPressureThreshold=500
```

You can tune those values and find more information about that at https://wayland.freedesktop.org/libinput/doc/latest/touchpad-pressure-debugging.html#touchpad-pressure-hwdb.

Specifically, `sudo libinput measure touchpad-pressure` can be used to inspect pressure values and resulting touch/palm detection.

## Poor sound quality when playing on laptop speaker on 44.1kHz sample rate

There is an issue that significantly drops sound quality on the laptop speakers at 44.1kHz (which does not appear in the Windows audio configuration). Perhaps it is caused by either DAC/driver's poor resampling code or misconfigured ALSA/driver. (```/proc/asound/PCH/codec#0``` reports that laptop speaker supports 44.1kHz)

To fix this, you need to avoid using 44.1kHz on ALSA hw:0,0 and also on PulseAudio.

For PulseAudio, since the default configuration of PulseAudio uses 44.1kHz as the main, you have to the change parameter `default-sample-rate` in PulseAudio daemon.conf to `48000`.

For PipeWire, it is set as 48kHz by default.

Note that the same configuration that causes low sound quality on the laptop speakers does not happen on headphones (which supports 44.1kHz in the Windows configuration).

## Allow touchpad/keyboard on Wayland in slate mode

_Note: You don't have to do this, if you can using touchpad/keyboard on Wayland in slate mode (perhaps you're using a newer version of libinput)_

By default, libinput disable usage of touchpad/keyboard when tablet mode is triggered (by slate/tablet position, in case of SLS).

So you cannot use touchpad/keyboard on Wayland in slate-mode, like on Windows. 

This is only an issue on Wayland not X11. And only on kernel versions that implement Surface tablet mode for SLS.

To fix this, you need to add the following quirk / hwdb entry to `/etc/libinput/local-overrides.quirks` (create that file and directory if it doesn't exist):

```
[Microsoft Surface Laptop Studio Built-In Peripherals]
MatchName=*Microsoft Surface*
MatchDMIModalias=dmi:*svnMicrosoftCorporation:*pnSurfaceLaptopStudio:*
ModelTabletModeNoSuspend=1
```

There is alternative way, by re-modprobe ```surface_aggregator_tabletsw``` with parameter of ```tablet_mode_in_slate_state=N```, note that this method also disable Linux tablet mode event from being triggered when put device in slate mode.

For more information see [here](https://github.com/linux-surface/linux-surface/issues/851#issuecomment-1172952359)

## NVIDIA GPU locked at 10W power limit

For whatever reason, the NVIDIA dGPU in the SLS will get locked to a 10W power limit (the full power limit is 50W) upon the GPU entering and exiting the D3cold state.

There are two ways to fix this issue:
- Disable Runtime D3 on NVIDIA driver versions >525.
- Downgrade to driver version 525.147.05.

For the first method, you can disable Runtime D3 by add the following to `/etc/modprobe.d/nvidia-pm.conf`.

```
options nvidia "NVreg_DynamicPowerManagement=0x00"
```

Or by using the [EnvyControl](https://github.com/bayasdev/envycontrol) utility.

```
sudo envycontrol -s hybrid --rtd3 0
```

You can verify that Runtime D3 is disabled by running:

```
cat /sys/bus/pci/devices/0000:f3:00.0/power_state
```

Which should always return `D0` even if the GPU is not being utilized. Note that this method will decrease battery life because the GPU is always powered on. Also, disabling Runtime D3 will only restore 35W out of the maximum 50W, the remaining 15W is handled by Dynamic Boost, however the Dynamic Boost daemon, `nvidia-powerd` does not seem to work properly on the SLS.


For the second method, you'll have to download the [525.147.05 installer .run file](https://www.nvidia.com/download/driverResults.aspx/213920/en-us/) and extract the contents by running:

```
./NVIDIA-Linux-x86_64-525.147.05.run --extract-only
```

Then, you'll have to patch the driver files in order to make it work on newer kernel versions (6.8+).

- [GCC-14 patch](https://aur.archlinux.org/cgit/aur.git/tree/gcc-14.patch?h=nvidia-525xx-utils)
- [Kernel 6.8 patch](https://aur.archlinux.org/cgit/aur.git/tree/kernel-6.8.patch?h=nvidia-525xx-utils)
- [Kernel 6.10 patch](https://aur.archlinux.org/cgit/aur.git/tree/kernel-6.10.patch?h=nvidia-525xx-utils)

After patching the relevant files, you can install the drivers by running the `nvidia-installer` file found in the root of the extracted driver folder.

The benefits of this approach is that this driver is the final version where you can manually set the GPU power limit using:

```
nvidia-smi -pl 50
```

Which will unlock the full performance of the GPU. Also, you do not have to disable Runtime D3 on 525.147.05, meaning you'll be able to squeeze out more battery life by fully powering down the GPU.
