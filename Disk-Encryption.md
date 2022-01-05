## Disk Encryption on Devices with Keyboard Connected via the Surface Aggregator Module

On devices where the keyboard is connected via the Surface Aggregator Module, i.e. the Surface Laptop 2, 3, and 4, the Surface Book 3, as well as the Surface Laptop Studio, you need to ensure that the required drivers are included in the initramfs/initrd.
To do this, you need to ensure that the following modules are included in the initramfs/initrd (e.g. by editing `mkinitcpio.conf`):

- `surface_aggregator`, `surface_aggregator_registry`, `surface_hid_core`, and `surface_hid`
- `pinctrl_amd` (only on the AMD models)
- `intel_lpss` and `intel_lpss_pci` (only on the Intel models)
- `8250_dw` (required for communication with the embedded controller)

Depending on whether GPIO support was compiled into your kernel, you may also need to include the following module:

- `pinctrl_icelake` for Ice Lake CPUs (Surface Laptop 3/Surface Book 3)
- `pinctrl_tigerlake` for Tiger Lake CPUs (Surface Laptop 4/Surface Laptop Studio)