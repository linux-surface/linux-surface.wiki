# Current State

## AMD

Surface-aggregator module is not loading due to pinctrl-amd not loading.  Assistance debugging is required, see issue [#425](https://github.com/linux-surface/linux-surface/issues/425).
Until this is resolved, keyboard, trackpad, battery status, etc will not function.

### Screen freezes with corruption on boot

AMDGPU driver is not loading due to a IOMMU violation<sup>[ref](https://gitlab.freedesktop.org/drm/amd/-/issues/1204)</sup>, this can be worked around in a couple of ways.  One is setting `nomodeset` on boot, another is setting `iommu=off`.  By disabling the IOMMU you are disabling a security feature.

### Quiet static instead of audio

Audio works, but if you reboot from windows into Linux without fully powering off something about the audio is left in a state Linux does not know how to get out of.

## Intel

No details currently available, if you have a SL4 Intel start with providing ACPI dumps as per [Contributing acpidumps](https://github.com/linux-surface/linux-surface/wiki/Testers-and-Contributing#contributing-acpidumps).