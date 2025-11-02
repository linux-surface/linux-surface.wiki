### Using the Built-In Keyboard with Disk Encryption

You need to ensure that the following modules are included in the initramfs/initrd (e.g. by editing mkinitcpio.conf):

- `surface_aggregator`, `surface_aggregator_registry`, `surface_aggregator_hub`, `surface_hid_core`, and `surface_hid`
- `intel_lpss` and `intel_lpss_pci`
- `8250_dw` (required for communication with the embedded controller)

### Rebooting gets stuck at the Surface logo

Add `reboot=pci` to your kernel boot parameters.

### `nvidia-smi` fails to communicate with GPU
```
NVIDIA-SMI has failed because it couldn't communicate with the NVIDIA driver. Make sure that the latest NVIDIA driver is installed and running.

```
If you've attempted to reinstall drivers without success, turn off secure boot and troubleshoot again. 

### FAQ
* **Q:** How to speed up detaching the keyboard after pressing the button?
  <br>
  **A:** Install the [surface-dtx-daemon](https://github.com/linux-surface/surface-dtx-daemon). See [here](https://github.com/linux-surface/surface-aggregator-module/wiki/Clipboard-Detachment-for-Surface-Book-2-and-3) for more information.

* **Q:** How do I use the discrete GPU?
  <br>
  **A:** Have a look at the [Surface Hotplug Wiki](https://github.com/linux-surface/surface-hotplug/wiki).

* **Q:** How do I prevent the dGPU from throttling?
  <br>
  **A:** Change the performance mode. Consult the [Surfae Aggregator Module Wiki](https://github.com/linux-surface/surface-aggregator-module/wiki/Performance-Modes) for details. Note: This only works when the AC is connected.