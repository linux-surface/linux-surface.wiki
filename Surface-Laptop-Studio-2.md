## Working Linux distributions
I have tried two Linux distributions: Debian and Ubuntu.\
Debian did not boot after installing.\
Ubuntu however worked just fine, after following the general installation instructions, most things worked, except the touchpad (more on this below).\
Other users have reported that Fedora and PopOS work as well.

## Getting the touchpad to work
_There is a chance that your touchpad works well after installation (confirmed with Ubuntu 25.10). If so, you can ignore these steps._
You might notice that your touchpad does not work as intended. Instead, it functions like a touchscreen, mapping 1-to-1 to the screen when touching it. To fix this, you can follow the steps below to install a beta version of IPTSD, which fixes this issue. Later, these changes will likely be merged into the repository, so there is a chance you do not have to do this.

1. Go to [this action](https://github.com/linux-surface/iptsd/actions/runs/8767400244) and download the file that corresponds to your distro (only tested on Ubuntu 24.04 choosing debian-latest). Unfortunately, you need to be logged in to GitHub in order to download this file.
2. Extract the zip file
3. Open the folder debian-latest from the command line, and execute ```sudo dpkg -i iptsd_2-1_amd64.deb```
4. Reboot your surface.

Keep in mind that every time you ```apt upgrade```, it will reinstall the old IPTSD and break your touchscreen again.
Steps from [here](https://github.com/linux-surface/linux-surface/issues/1272#issuecomment-2067776645).

If after this the touchpad works, but not very well, you might have to calibrate the touchpad. To do this, create a file ```/etc/iptsd.d/50-touchpad.conf``` with contents
```
[Device]
Vendor = 0x045E
Product = 0x0C46

[Contacts]
Neutral = average
NeutralValue = 10
PeakSuppressionRadius = 2
PeakSuppressionFactor = 0.25
ActivationThreshold = 20
DeactivationThreshold = 16
OrientationThresholdMax = 90

```
Afer this, reboot the surface laptop.\
Steps from [here](https://github.com/linux-surface/linux-surface/issues/1272#issuecomment-2073275842).

## Ongoing development
Ongoing development can be found in this issue [here](https://github.com/linux-surface/linux-surface/issues/1272).
