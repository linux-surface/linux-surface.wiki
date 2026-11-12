## grub Issues with UEFI

On the Surface Pro 8 it may be necessary to downgrade the UEFI version before installing distributions that use grub to boot (e.g., Ubuntu, Fedora). If you only see a Windows logo when trying to boot, you are probably affected. Distributions that use systemd-boot (e.g., Arch, Manjaro) are not affected. For detailed information, see issue #1179.

## Enable 120Hz

The panel supports 120Hz, but `xrandr` will not switch to it if you only pass `--rate`; mode and rate have to be set together:

```
xrandr --output eDP-1 --mode 2880x1920 --rate 120
```

60Hz stays available, switch back with `--rate 60`. This works on X11; on Wayland 120Hz can be selected from the display settings directly.

If the internal panel is switched off because you are using an external monitor, enable it first with `xrandr --output eDP-1 --auto`.

<details>

<summary>If 120Hz still flickers: the old EDID override</summary>

1. Generate a working EDID with [CRU](https://www.monitortests.com/download/cru/cru-1.5.1.zip) — a Windows tool that runs fine under wine. Remove the 60Hz modes described in [#825](https://github.com/linux-surface/linux-surface/issues/825).
2. Save it as `/usr/lib/firmware/edid/edid.bin`.
3. Add it to the initramfs:
   - Arch: `FILES="/usr/lib/firmware/edid/edid.bin"` in `/etc/mkinitcpio.conf`, then `sudo mkinitcpio -P`
   - Fedora/CentOS/RHEL: `install_items+=" /usr/lib/firmware/edid/edid.bin "` in `/etc/dracut.conf.d/99-local.conf`, then `sudo dracut --regenerate-all --force`
   - Debian/Ubuntu: drop a hook script in `/etc/initramfs-tools/hooks/` that copies the file, then `sudo update-initramfs -u -k all`
4. Add `drm_kms_helper.edid_firmware=eDP-1:edid/edid.bin` to `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub` and regenerate the grub config.
5. Reboot.

This hides the 60Hz modes; undo steps 3 and 4 to get them back.

</details>

