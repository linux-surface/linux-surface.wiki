### Rebooting gets stuck at the Surface logo

Add `reboot=pci` to your kernel boot parameters. This seems to be no longer necessary on recent kernels.

If using the kernel boot parameter `intel_iommu=on`, this may not work, the fix is to disable iommu. You can track the issue [on the intel precise touch repo](https://github.com/linux-surface/intel-precise-touch/issues/3 )

### Using thermald to avoid thermal throttling

Install `thermald` for your distro, on many distros it might be installed by default. Have a look at [contrib/thermald](https://github.com/linux-surface/linux-surface/tree/master/contrib/thermald) for an example configuration.