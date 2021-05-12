# Current State

## AMD

The Surface Laptop 4 15" AMD requires the latest linux-surface kernel as of 2021-05-12 for Keyboard, Trackpad, and battery support.

There is a device specific patch in the i8259 driver for device SKU "Surface_Laptop_4_1952:1953", this will likely need to be updated for other 15" models as well as 13" models.  [code](https://github.com/linux-surface/kernel/blob/0c2ae615636518c3975e7b907623caf114f925e6/arch/x86/kernel/i8259.c#L309)

You will need to open an issue with the output of `dmidecode -t system` or file a pull request.


### Screen freezes with corruption on boot

AMDGPU driver is not loading due to a IOMMU violation<sup>[ref](https://gitlab.freedesktop.org/drm/amd/-/issues/1204)</sup>, this can be worked around in a couple of ways.  One is setting `nomodeset` on boot, another is setting `iommu=off`.  By disabling the IOMMU you are disabling a security feature.

### Quiet static instead of audio

Audio works, but if you reboot from windows into Linux without fully powering off something about the audio is left in a state Linux does not know how to get out of.


## Intel

No details currently available.