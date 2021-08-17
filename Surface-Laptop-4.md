# AMD

See [Supported-Devices-and-Features](https://github.com/linux-surface/linux-surface/wiki/Supported-Devices-and-Features)
for current feature matrix.

## Kernel

The linux-surface kernel is currently required for the Surface Laptop 4 AMD 15" to function.

The following patches are required:
* pinctrl-amd HID
* Quirk providing IRQ7 override supporting pinctrl-amd interrupt

The following patches are required for additional functionality:
* Suspend
  * TODO

## Issues and Workarounds

### Screen freezes with corruption on boot

If the screen freezes during boot with some horizontal line corruption, it is possible the amdgpu driver is encountering an IOMMU violation<sup>[ref](https://gitlab.freedesktop.org/drm/amd/-/issues/1204)</sup>.

Setting `amd_iommu=force_isolation` appears to result in a functional system, a crash has not yet been observed.

Alternatively, `nomodeset` will cause the amdgpu driver to be prevented from loading.
Disabling the IOMMU security feature with `amd_iommu=off iommu=off` also appears to work.
Setting `pci=noats` the system appears to function for a while, but graphics locks up later, maybe PM related, tends to occur after screen turning off.  

### Quiet static instead of audio

It has been observed that this occurs if Windows is booted before rebooting to Linux.
Fully turn off the system and boot directly into Linux and try again.

### Backlight control not working

ACPI backlight control (`/sys/class/backlight/acpi_video0`) does not seem to be working.
Try adding `acpi_backlight=vendor` to the kernel parameters.
This will remove the ACPI backlight device and should leave the `amdgpu_bl0` device, which should be functional.


# Intel

- `nomodeset` seems to aleviate [system instability](https://github.com/linux-surface/linux-surface/issues/538) but sacrifices significant video performance and [prevents brightness adjustments from being made](https://github.com/linux-surface/linux-surface/issues/535).
- [Wifi / networking may be unstable](https://github.com/linux-surface/linux-surface/issues/539).
- [Touchscreen doesn't work](https://github.com/linux-surface/linux-surface/issues/532).