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

By setting nomodeset, the amdgpu driver will be prevented from loading.  
By setting `pci=noats` the system appears to function for a while, but appears to freeze later.  
By disabling the IOMMU security feature `amd_iommu=off` and `iommu=off`.  

### Quiet static instead of audio

It has been observed that this occurs if Windows is booted before rebooting to Linux.
Fully turn off the system and boot directly into Linux and try again.


# Intel

No details currently available.