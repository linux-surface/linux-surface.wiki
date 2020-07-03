_Note: At the moment, support for the Surface Book 3 is still in development._
_This includes keyboard and touchpad support, which are currently available (in an experimental state) ont he `features/sb3-v2` branch of the [Surface Aggregator Module repository](https://github.com/linux-surface/surface-aggregator-module/tree/feature/sb3-v2)._
_If you want to have keyboard and touchpad support right now, you will need to install the module from that branch._
_Consult the [Surface Aggregator Module Wiki](https://github.com/linux-surface/surface-aggregator-module/wiki/Testing-and-Installing) for details on how to do that._


### Rebooting gets stuck at the Surface logo

Add `reboot=pci` to your kernel boot parameters.