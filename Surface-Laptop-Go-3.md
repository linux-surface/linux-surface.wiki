## Battery Status

On Ubuntu 24.04 and the last several LTS releases with the Ubuntu mainline kernel, laptop does not report battery status, but is otherwise the laptop is functional and usable. In this state, when the battery runs empty, the laptop suddenly goes black with no warning.

After installing the kernel package from the [provided repo](https://github.com/linux-surface/linux-surface/wiki/Installation-and-Setup#Debian--Ubuntu), the battery percentage and charge/discharge state appeared immediately with no further configuration required, and works like most other linux laptops.

## Fingerprint

On Ubuntu 24.04 with surface kernel, fingerprint reader is not recognized with `fprintd` with error "No devices available".

You can use [libprintf](https://github.com/xerootg/libfprint) or on arch, this [package definition](https://github.com/xerootg/libfprint-elanmoc2-slg3-git) to get it all working by compiling/installing it for your distro.

## Performance Modes

Untested