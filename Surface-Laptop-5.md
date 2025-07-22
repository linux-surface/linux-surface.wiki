## Machine Power State/Operation
### Overall
- ACPI S4 (platform ACPI hibernation or regular hibernation) does not work.
- Suspending is buggy and have some bug that the system cannot resume in many cases, some cases reported that it is able to do resuming.
- S0ix, ACPI S4 (platform ACPI hibernation or regular hibernation), ACPI rebooting and regular rebooting, Suspending is not yet fully tested.
### Shutdown
  - It is seeem to be powered off, but it is actually being on.
  - Please leave a comment at https://github.com/linux-surface/linux-surface/issues/1058. The Surface Pro 9 experienced a similar issue and we have found an in-kernel workaround for it. This workaround still needs testing and validation on the Surface Laptop 5 and thus hasn't been enabled for it yet.
  - Alternative workarounds: See in [here](https://github.com/linux-surface/linux-surface/wiki/Intel-12th-Generation-Devices-Issues#s5-acpi-shutdown-or-regular-shutdown-does-not-work)
### Suspend
  - Symptoms: (TBA)
  - Workarounds: (N/A yet)
### Disk Encryption
  - To get disk encryption to work, the following modules needed to be added
```
pinctrl_alderlake
intel_lpss
intel_lpss_pci
8250_dw
surface_hid_core
surface_hid
surface_aggregator_registry
surface_aggregator_hub
surface_aggregator
hid_multitouch
```