_Note: At the moment, support for the Surface Book 3 is still in development._
_This includes keyboard and touchpad support, which are currently available (in an experimental state) ont he `features/sb3-v2` branch of the [Surface Aggregator Module repository](https://github.com/linux-surface/surface-aggregator-module/tree/feature/sb3-v2)._
_If you want to have keyboard and touchpad support right now, you will need to install the module from that branch._
_Consult the [Surface Aggregator Module Wiki](https://github.com/linux-surface/surface-aggregator-module/wiki/Testing-and-Installing) for details on how to do that._


### Rebooting gets stuck at the Surface logo

Add `reboot=pci` to your kernel boot parameters.

### FAQ
* **Q:** How to speed up detaching the keyboard after pressing the button?
  <br>
  **A:** Install the [surface-dtx-daemon](https://github.com/linux-surface/surface-dtx-daemon). See [here](https://github.com/linux-surface/surface-aggregator-module/wiki/Clipboard-Detachment-for-Surface-Book-2-and-3) for more information.

* **Q:** How do I use the discrete GPU?
  <br>
  **A:** Have a look at the [Surfae Aggregator Module Wiki](https://github.com/linux-surface/surface-aggregator-module/wiki/Discrete-GPU).

* **Q:** How do I prevent the dGPU from throttling?
  <br>
  **A:** Change the performance mode. Consult the [Surfae Aggregator Module Wiki](https://github.com/linux-surface/surface-aggregator-module/wiki/Performance-Modes) for details. Note: This only works when the AC is connected.