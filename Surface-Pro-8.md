## Hardware

| Component | Details |
|-----------|---------|
| CPU | Intel Core i7-1185G7 (Tiger Lake) |
| IPU | Intel IPU6 (PCI 8086:9a19) |
| Display | 2880x1920 eDP, 60Hz and 120Hz |
| Front camera | OmniVision OV5693 (INT33BE, I2C2) |
| Rear camera | OmniVision OV13858 (OVTID858, I2C3) |
| IR camera | ST VD55G0 (SMO55F0, I2C3) |
| WiFi | Intel Wi-Fi 6 AX201 (8086:a0f0) |

## Linux Support Status

| Feature | Status | Notes |
|---------|--------|-------|
| Rear camera | ✅ Working | linux-surface 6.17+; upstream version accepted into `media.git/next` for 7.5 |
| Front camera | 🧪 Partial | Mainline 7.4+; `-surface` branch will pick it up on its next rebase |
| IR camera | 🚫 Not supported | VD55G0 v5 under review on linux-media; tested on SP9 (v5) and SP8 (v4); no driver in either tree yet |
| 120Hz | ✅ Working | One `xrandr` command, see below |
| Touchscreen | ✅ Working | linux-surface kernel; upstream IPTS driver v12 under review on linux-input |
| Type Cover | ✅ Working | |
| Suspend | ✅ Working | |

## Notes

**Cameras.** The `-surface` branch and mainline have drifted apart here, in
opposite directions:

- *Front camera (OV5693)* works on mainline 7.4 and later, and does not work
  on the `-surface` branch. `ov5693` only starts programming `MIPI_CTRL00` to
  ungate the CSI-2 clock lane there; without that write the IPU6 receiver gets
  no frames at any resolution. The branch will pick this up on its next rebase.
- *Rear camera (OV13858)* is the other way round. Mainline's driver requests no
  regulators at all, so the sensor never powers up and probe fails with `-5`.
  linux-surface has carried an equivalent patchset since 6.17. The upstream
  version (v5) was accepted into `media.git/next` on 2026-11-30
  (`89352ca6c`, `0b19af378`) and is expected in 7.5; it is not in mainline
  7.4-rc6 yet.
- *IR camera (VD55G0)*: v5 is under review on linux-media, with Surface Pro 8
  entries; it was tested on SP9 (v5) and SP8 (v4). There is no driver in
  either tree yet.

**Orientation.** Both sensors are mounted upside down while reporting a
rotation of 0, so frames arrive rotated by 180 degrees. linux-surface already
lists both sensors in `upside_down_sensor_dmi_ids`; the upstream ipu-bridge
patch that marks both Surface Pro 8 sensors as upside down was accepted into
`media.git/next` (`7969a6f4`) and is expected in 7.5. Until it reaches
mainline, pass `-o rot180` to `cam` or flip in the application.

**Thermals.** The surface aggregator registry patch adding the Surface Pro 8
thermal sensors and fan was accepted into platform-drivers-x86
`review-ilpo-next` (`3c2ca14d29af`) and is expected in 7.5; it is not in
mainline 7.4-rc6 yet.

**Colours.** There are no IPA tuning files for either sensor (`ov5693.yaml`,
`ov13858.yaml`), so libcamera falls back to `uncalibrated.yaml` and colours
come out washed out. This is independent of the kernel version.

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

## grub Issues with UEFI

On the Surface Pro 8 it may be necessary to downgrade the UEFI version before installing distributions that use grub to boot (e.g., Ubuntu, Fedora). If you only see a Windows logo when trying to boot, you are probably affected. Distributions that use systemd-boot (e.g., Arch, Manjaro) are not affected. For detailed information, see issue #1179.
