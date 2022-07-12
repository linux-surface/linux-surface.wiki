## Disk Encryption on Devices with Keyboard Connected via the Surface Aggregator Module

On devices where the keyboard is connected via the Surface Aggregator Module, i.e. the Surface Laptop 2, 3, and 4, the Surface Book 3, as well as the Surface Laptop Studio, you need to ensure that the required drivers are included in the initramfs/initrd.
To do this, you need to ensure that the following modules are included in the initramfs/initrd (e.g. by editing `mkinitcpio.conf`):

- `surface_aggregator`, `surface_aggregator_registry`, `surface_aggregator_hub`, `surface_hid_core`, and either `surface_hid` (Surface Laptop 3/Surface Book 3 and later) or `surface_kbd` (Surface Laptop 1 and 2).
- `pinctrl_amd` (only on the AMD models)
- `intel_lpss` and `intel_lpss_pci` (only on the Intel models)
- `8250_dw` (required for communication with the embedded controller)

Depending on whether GPIO support was compiled into your kernel, you may also need to include the following module:

- `pinctrl_icelake` for Ice Lake CPUs (Surface Laptop 3/Surface Book 3)
- `pinctrl_tigerlake` for Tiger Lake CPUs (Surface Laptop 4/Surface Laptop Studio)

Example for adding keyboard drivers to Fedora 35:
- `sudo echo "add_drivers+=\042 surface_hid_core surface_hid surface_aggregator_registry surface_aggregator \042 " > /etc/dracut.conf.d/surface.conf` this will create a file with parameters for adding modules to initramfs
- `sudo dracut --force --regenerate-all` rebuild initramfs

Example for adding keyboard drivers to Debian:
- `# echo -e "8250_dw\nsurface_hid_core\nsurface_hid\nsurface_aggregator_registry\nsurface_aggregator_hub\nsurface_ggregator" >> /etc/initramfs-tools/modules`   
 ### this will add the modules to the initramfs-configuration. sudo echo -e won't work because the process has to write into /etc
- `# update-initramfs -u`  ###  this rebuilds the current initramfs.
- make sure that you either have **pinctrl_amd**, **pinctrl_icelake** or **pinctrl_tigerlake** in the modules, depending on your CPU (SP8 has tigerlake)
- make sure that you have **intel_lpss** and **intel_lpss_pci** activated if you have an intel CPU.

It is important to remember that all manipulations to rebuild iniramfs and add surface modules are done on a system booted from the linux-surface kernel.