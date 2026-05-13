## Disable "Secure Core" to Boot from USB

If Secure Core is enabled in UEFI, then booting from USB Storage will not be attempted.

Disable Secure Core during steps 3 or 4 of the [Installation and Setup Guide](https://github.com/linux-surface/linux-surface/wiki/Installation-and-Setup) (at the same time as when you adjust the secure boot settings)

Secure Core can be re-enabled once the OS and patched surface kernel are fully installed.

## Screen flickering

  To solve it:
  1. open `/etc/default/grub`
  2. add `i915.enable_psr=0` to `GRUB_CMDLINE_LINUX_DEFAULT`
  looks like: `GRUB_CMDLINE_LINUX_DEFAULT="i915.enable_psr=0"`

  ref: https://github.com/linux-surface/linux-surface/issues/862#issuecomment-1234634343

## ACPI interrupt storm

An interrupt storm can be triggered by various actions, including closing the lid with the charger plugged in, hot-plugging a thunderbolt device or resuming from suspend via the lid switch. When triggered, the kernel `dmesg` log gets flooded with thousands of errors about bogus ACPI events.

To mitigate it:
- Add `pci=hpiosize=0` to the kernel cmdline.

  ref: https://github.com/linux-surface/linux-surface/issues/1082#issuecomment-2241851384

## Erratic touchscreen behaviour

The touchscreen may behave erratically due to wrong or missing calibration values. 

To fix this, remove any existing calibration files present and create a new calibration file with the below values in `/etc/iptsd.d/` (for example `/etc/iptsd.d/91-calibration.conf`), reboot your SP9 and your touchscreen should be smooth as butter:

```
[Contacts]
ActivationThreshold = 24
DeactivationThreshold = 20
OrientationThresholdMax = 5
```

Source: https://github.com/linux-surface/iptsd/issues/171#issuecomment-2359625900 

## Hardware power and volume buttons

On some distributions, the hardware power and volume buttons may work intermittently or not at all. 

The actual issue at hand is a race condition between two drivers: `soc_button_array` gets loaded before `pinctrl_tigerlake`, fails to talk to the GPIO device and fails.

To fix this, either run 
```
sudo modprobe -r soc_button_array && sudo modprobe soc_button_array 
```

after every reboot or add the `pinctrl_tigerlake` module to your `initramfs`.

Source: https://github.com/linux-surface/linux-surface/issues/1392#issuecomment-1989558759

### If your distribution uses mkinitcpio

Add `pinctrl_tigerlake` to the end of the `/etc/initramfs-tools/modules` file, then update the `initramfs` for all your kernels 

```
sudo update-initramfs -u -k all
```

and restart your SP9.

### If your distribution uses dracut
Create a new file in `/etc/dracut.conf.d/fix_hardware_buttons.conf` with the below content:

```
force_drivers+=" pinctrl_tigerlake "
```

and rebuild the `initramfs` for all your kernels

```
sudo dracut -f --regenerate-all
```

and restart your SP9.

## Machine Power State/Operation

### Overall
- S0ix operates normally but poor-power-saving on S0ix runtime screen-off.
- Shutdown should work properly with kernels v6.1.12-2 and later. If you experience any issues, please have a look at https://github.com/linux-surface/linux-surface/issues/1058 and leave a comment.
- For hibernation, you may have to set the hibernate mechanism in PM/init system to hibernate-then-reboot. (For systemd, you have to set `HibernateMode=reboot` in /etc/systemd/sleep.conf and then reboot)

### S0ix
  the full log [s0ix.log](https://github.com/linux-surface/linux-surface/files/10014240/s0ix.log)
  `./s0ix-selftest-tool.sh -r off` shows:
  > Your system achieved the runtime PC10 state during Screen OFF,     
  > but the residency is too low and need to do the further debugging:   0.01%

  It passes the runtime-screen-off check but has a very low score. However, after command execution, there is always a ticking noise pulse near the charging port, that happens every second, if listen closely you can hear some white noise. Don't know if it does damage to the hardware, a reboot fixes this.