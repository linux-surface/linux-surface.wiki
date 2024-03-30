# AMD

See [Supported-Devices-and-Features](https://github.com/linux-surface/linux-surface/wiki/Supported-Devices-and-Features)
for current feature matrix.

## Kernel

The linux-surface kernel is currently required for the Surface Laptop 4 AMD 15" to function.

<details><summary>Details of patches</summary>

The following patches are required for surface modules  to load:

* Quirk providing IRQ7 override supporting pinctrl-amd interrupt
  * Provided in linux-surface kernel
  * [Initial Quirk SL4A15"](https://github.com/linux-surface/kernel/commit/25baf27d6d76f068ab8e7cb7a5be33218ac9bd6b#diff-37580be11121c77fe0ad90f2e87395a13436f11fe8eceecbe598afcaf9602edc)
  * [Add SL4A13" to Quirk](https://github.com/linux-surface/kernel/commit/bcfbe8f734b1cbed098fd14069caf381cdd3b8a3#diff-37580be11121c77fe0ad90f2e87395a13436f11fe8eceecbe598afcaf9602edc)

The following patches are required for additional functionality:

* Suspend - Partial support, still WIP
  * Enable pinctrl-amd as wakeup source [acd47b9f28e5](https://git.kernel.org/torvalds/c/acd47b9f28e5)
    * Will be included in 5.15
    * Included in linux-surface kernel
  * [AMD-PMC ACPI ID addition](https://github.com/linux-surface/kernel/commit/8d39cf4e302f69eb34e21ce9a535fb3616fe45e6)
    * Included in linux-surface kernel
    * Included in 5.14.14
    * Will be included in 5.15
  * [AMD-PMC s2idle ACPI ID special casing](https://github.com/linux-surface/kernel/pull/106)
    * Included in linux-surface kernel
    * Included in 5.14.14
    * Will be included in 5.15
  * [Disable interrupts improperly left enabled by firmware on AMD GPIO controller](https://github.com/linux-surface/kernel/pull/107)
    * Included in linux-surface kernel
    * Will be included in TBD
* Power button (useful for resume from suspend)
  * [soc-button-array probe fixes](https://github.com/linux-surface/kernel/pull/108)
    * Included in linux-surface kernel
</details>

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

_This is reportedly no longer required on the latest kernels (v6.2 and upwards)._

On older kernels, ACPI backlight control (`/sys/class/backlight/acpi_video0`) does not seem to be working.
You can try adding `acpi_backlight=vendor` to the kernel parameters.
This will remove the ACPI backlight device and should leave the `amdgpu_bl0` device, which should be functional.

On newer kernels, however, adding this parameter may break the backlight.
If you encounter any issues, please make sure to test both variations with the same kernel version.
In particular, try removing the option if you have it set already and are experiencing this problem after an update.

### Using the Built-In Keyboard with Disk Encryption
See [Disk Encryption](https://github.com/linux-surface/linux-surface/wiki/Disk-Encryption).

# Intel

- `nomodeset` seems to aleviate [system instability](https://github.com/linux-surface/linux-surface/issues/538) but sacrifices significant video performance and [prevents brightness adjustments from being made](https://github.com/linux-surface/linux-surface/issues/535).
- Adding `enable_guc=3` to the i915 kernel module options can lower power consumption by 1-2W (tested on Arch w/ kernel 6.8.2) 
- [Wifi / networking may be unstable](https://github.com/linux-surface/linux-surface/issues/539).