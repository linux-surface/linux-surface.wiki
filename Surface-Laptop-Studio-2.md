## Working Linux distributions

Ubuntu (including 25.10 / 26.04 LTS), Fedora, Arch Linux, and Pop!_OS have been reported to work well after following the general [Installation and Setup](https://github.com/linux-surface/linux-surface/wiki/Installation-and-Setup) guide.

## Touchpad & Touchscreen

On **linux-surface kernel v6.18.2 and newer**, the `045E:0C46` touchpad quirk (`MT_QUIRK_SKIP_MODESET_ON_HW_OPEN_CLOSE`) is built into the kernel, and the `linux-surface/iptsd` preset (`surface-laptop-studio-2.conf`) is packaged in `iptsd`. The old 2024 CI artifact workaround is no longer needed.

### If you are on `iptsd` <= 3.1.1 (before upcoming PRs land)

Until the following `iptsd` fixes are included in a tagged release:
- `linux-surface/iptsd#225` (preserve `BTN_LEFT` during click-and-drag)
- `linux-surface/iptsd#235` (skip idle detection below `deactivation_threshold`)
- `linux-surface/iptsd#221` (hide duplicate raw `Intel Touch Host Controller*` input nodes)
- `linux-surface/iptsd#219` & `#224` (`iptsd@.service` / udev lifecycle across boot and `change` events)
- `linux-surface/iptsd#239` (One-Euro position smoothing, `MSC_TIMESTAMP`, updated SLS2 preset, and `libinput` quirk)

you can apply the configuration bits immediately without recompiling:

1. **Hide duplicate raw `ithc` input nodes from `libinput`** (`/etc/udev/rules.d/65-hide-raw-ithc.rules` — numbered `65-*` so it runs after `60-input-id.rules`):

   ```udev
   SUBSYSTEM=="input", ATTRS{name}=="Intel Touch Host Controller*", \
     ENV{LIBINPUT_IGNORE_DEVICE}="1", \
     ENV{ID_INPUT}="", ENV{ID_INPUT_TOUCHSCREEN}="", ENV{ID_INPUT_TOUCHPAD}="", \
     ENV{ID_INPUT_MOUSE}="", ENV{ID_INPUT_TABLET}=""
   ```

2. **Avoid dropped fast swipes and enable palm rejection in `iptsd`** (`/etc/iptsd.d/50-sls2-touchpad.conf`):

   ```ini
   [Device]
   Vendor = 0x045E
   Product = 0x0C46

   [Touchpad]
   DisableOnPalm = true

   [Contacts]
   PositionThresholdMax = 5.0
   ```

   *(If you build `iptsd` with `linux-surface/iptsd#239` for One-Euro smoothing, also add `OneEuroFilter = true`, `OneEuroMinCutoff = 1.8`, `OneEuroBeta = 0.45`, `OneEuroDCutoff = 1.0`.)*

3. **Add `libinput` size/palm thresholds** (`/etc/libinput/local-overrides.quirks`):

   ```ini
   [Microsoft Surface Laptop Studio 2 Touchpad (IPTSD)]
   MatchName=IPTSD Virtual Touchpad 045E:0C46
   MatchUdevType=touchpad
   AttrSizeHint=120x77
   AttrInputProp=+INPUT_PROP_PRESSUREPAD
   AttrTouchSizeRange=20:10
   AttrThumbSizeThreshold=1350
   AttrPalmSizeThreshold=1750
   ```

Reload udev (`sudo udevadm control --reload-rules`) and reboot (or restart `iptsd`).

## `s2idle` Suspend Hang (NVIDIA GPU Models)

Models with the discrete NVIDIA GPU only support `s2idle` (no ACPI S3) and can hang on suspend entry due to an interaction between `ithc` and the NVIDIA driver ([#1014](https://github.com/linux-surface/linux-surface/issues/1014)).

A workaround (`50-ithc-unbind.sh` systemd-sleep unbind/rebind hook + `nvidia-s0ix.conf`) is available in [`contrib/surface-laptop-studio-2/`](https://github.com/linux-surface/linux-surface/tree/master/contrib/surface-laptop-studio-2) (pending [#2406](https://github.com/linux-surface/linux-surface/pull/2406)).

## Optional: Custom Touchpad Acceleration Curve

`libinput >= 1.23` supports `LIBINPUT_ACCEL_PROFILE_CUSTOM` curves for finer low-speed precision and flick acceleration:
- **GNOME 51+:** Supports custom pointer acceleration profiles natively via `gsettings` / Mutter.
- **GNOME < 51:** See the scoped `org.gnome.Shell@.service` `LD_PRELOAD` helper (`touchpad-accel-shim/`) in [`contrib/surface-laptop-studio-2/`](https://github.com/linux-surface/linux-surface/tree/master/contrib/surface-laptop-studio-2).

## Ongoing Development & Troubleshooting

- Touchpad tracking: [#1272](https://github.com/linux-surface/linux-surface/issues/1272), [#1935](https://github.com/linux-surface/linux-surface/issues/1935), [iptsd#208](https://github.com/linux-surface/iptsd/issues/208)
- `s2idle` suspend with NVIDIA: [#1014](https://github.com/linux-surface/linux-surface/issues/1014)
