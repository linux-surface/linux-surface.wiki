


### Using the Built-In Keyboard with Disk Encryption

You need to ensure that the following modules are included in the initramfs/initrd (e.g. by editing mkinitcpio.conf):

- `surface_sam_ssh`, `surface_sam_sid`, and `surface_sam_sid_vhf`
- `pinctrl_amd` (only on the AMD/15" model)
- `intel_lpss` and `intel_lpss_pci` (only on the Intel/13" model)
- `8250_dw` (required for communication with the embedded controller)
- `hid`, `hid_generic`