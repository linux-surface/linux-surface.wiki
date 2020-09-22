### Using the Built-In Keyboard with Disk Encryption

You need to ensure that the following modules are included in the initramfs/initrd (e.g. by editing mkinitcpio.conf):

- `surface_aggregator`, `surface_keyboard`
- `intel_lpss` and `intel_lpss_pci`
- `8250_dw` (required for communication with the embedded controller)