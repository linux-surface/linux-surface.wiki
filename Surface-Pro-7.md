### Rebooting gets stuck at the Surface logo

Add `reboot=pci` to your kernel boot parameters.

If using the kernel boot parameter `intel_iommu=on`, this may not work, the fix is to disable iommu. You can track the issue [on the intel precise touch repo](https://github.com/linux-surface/intel-precise-touch/issues/3 )