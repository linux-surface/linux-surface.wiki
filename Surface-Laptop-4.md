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

Currently, as of Linux 5.15, the system cannot load the _amdgpu_ module with the IOMMU enabled and in _passthrough_ mode, this results in the screen locking up and likely displaying some graphics corruption when the _amdgpu_ module loads.  This is caused by the IOMMU blocking the PSP loading the firmware required for operation.<sup>[ref](https://gitlab.freedesktop.org/drm/amd/-/issues/1204)</sup>.


<details><summary>Example IOMMU error output</summary>

```
iommu ivhd0: AMD-Vi: Event logged [ILLEGAL_DEV_TABLE_ENTRY device=03:00.0 pasid=0x00000 address=0x11e880000 flags=0x0180]
AMD-Vi: DTE[0]: 6010000000000003
AMD-Vi: DTE[1]: 0000000100000005
AMD-Vi: DTE[2]: 200000010d09e013
AMD-Vi: DTE[3]: 0000000000000000
[drm] failed to load ucode SDMA0(0x0) 
[drm] psp gfx command LOAD_IP_FW(0x6) failed and response status is (0xF)
iommu ivhd0: AMD-Vi: Event logged [ILLEGAL_DEV_TABLE_ENTRY device=03:00.0 pasid=0x00000 address=0x11e885000 flags=0x0180]
AMD-Vi: DTE[0]: 6010000000000003
AMD-Vi: DTE[1]: 0000000100000005
AMD-Vi: DTE[2]: 200000010d09e013
AMD-Vi: DTE[3]: 0000000000000000
[drm] failed to load ucode CP_CE(0x8) 
[drm] psp gfx command LOAD_IP_FW(0x6) failed and response status is (0xF)
iommu ivhd0: AMD-Vi: Event logged [ILLEGAL_DEV_TABLE_ENTRY device=03:00.0 pasid=0x00000 address=0x11e888000 flags=0x0180]
AMD-Vi: DTE[0]: 6010000000000003
AMD-Vi: DTE[1]: 0000000100000005
AMD-Vi: DTE[2]: 200000010d09e013
AMD-Vi: DTE[3]: 0000000000000000
[drm] failed to load ucode CP_PFP(0x9) 
[drm] psp gfx command LOAD_IP_FW(0x6) failed and response status is (0xF)
iommu ivhd0: AMD-Vi: Event logged [ILLEGAL_DEV_TABLE_ENTRY device=03:00.0 pasid=0x00000 address=0x11e88e000 flags=0x0180]
AMD-Vi: DTE[0]: 6010000000000003
AMD-Vi: DTE[1]: 0000000100000005
AMD-Vi: DTE[2]: 200000010d09e013
AMD-Vi: DTE[3]: 0000000000000000
[drm] failed to load ucode CP_ME(0xA) 
[drm] psp gfx command LOAD_IP_FW(0x6) failed and response status is (0xF)
iommu ivhd0: AMD-Vi: Event logged [ILLEGAL_DEV_TABLE_ENTRY device=03:00.0 pasid=0x00000 address=0x11e893000 flags=0x0180]
AMD-Vi: DTE[0]: 6010000000000003
AMD-Vi: DTE[1]: 0000000100000005
AMD-Vi: DTE[2]: 200000010d09e013
AMD-Vi: DTE[3]: 0000000000000000
[drm] failed to load ucode CP_MEC1(0xB) 
[drm] psp gfx command LOAD_IP_FW(0x6) failed and response status is (0xF)
```
</details>

The current workaround that seems to be stable for this issue is to set `amd_iommu=off iommu=off` to disable the IOMMU.

Setting `amd_iommu=force_isolation` results in the IOMMU being configured to _translation_ mode instead of _passthrough_, and the system will boot and load the amdgpu module, however the long term stability of this is unknown, with some [reports](https://github.com/linux-surface/linux-surface/discussions/480) of this still resulting in lockups.

Alternatively, `nomodeset` will cause the amdgpu driver to be prevented from loading.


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