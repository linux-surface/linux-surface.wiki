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

### Debian Tips

#### Installation
- Debian 12/13: Use text installer with USB keyboard (no Surface Dock). Installer will not be able to find Surface Laptop keyboard or touchpad and will freeze.
- Debian 14: Graphical installation is possible with Surface Dock 2 (USB keyboard and mouse). Can also use USB keyboard directly. Surface Laptop keyboard and touchpad will not work, but installer should not freeze. 

#### Encryption - Debian 14 (Forky)
- Debian 14 switched from GRUB-level LUKS unlock to systemd-cryptsetup inside the initramf, so most modules will be present. Confirmed surface dock with external USB keyboard works for decrypt with no tweaks required.

- To get Surface Laptop 5 keyboard to work, only need to add the following modules to /etc/initramfs-tools/module and then run sudo update-initramfs -u -k all
```
# Surface bits needed *early* (before decrypt)
surface_aggregator_registry
surface_hotplug
```

#### Encryption - Debian 12 and Debian 13
- To get disk encryption to work, consider adding the following modules and regenerate initramfs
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