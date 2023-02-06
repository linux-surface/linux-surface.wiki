## How to get touch working properly on Surface Pro 4 The definitive guide
The package iptsd has an upstream bug which affects the Surface Pro 4, this can lead to phantom touch inputs which make it unusable. There are multiple things you can try to resolve this issue, these workarounds are mentioned in this issue (https://github.com/linux-surface/linux-surface/issues/1046). The first thing you can try is enable Wayland, according to a comment made in the issue it can make things better, to do this in Pop!_OS type in terminal ‘sudo nano /etc/gdm3/custom.conf’ here simply change the WaylandEnable value to true, use ctrl+o to save, press space to confirm and press ctrl+x to exit. Now type ‘sudo systemctl restart gdm’ to restart the Gnome Display Manager session, WARNING, this will end the current session so make sure that everything you were doing is saved. Once at login click on your username, then on the gear icon at the bottom of the screen and select Pop on Wayland, then log in. If you’re running another distro search the specific method for it, I assume that if your distro is running GNOME the method will be similar.
If this doesn’t work try this config for the iptsd.conf file that is located in `/etc/iptsd.conf`: 


If this does not work or you want to disable touch input partially in`/etc/iptsd.conf` change `DisableOnStylus = false’ to true (at least for build from recent commit of iptsd Github repo) and same for `DisableOnPalm` or if you want to disable it completely you can do it via libinput configuration.

## More Resources
Additional information [in the article](https://habr.com/en/post/494210/) (in Russian).

![Microsoft Surface Pro 4 + Ubuntu](https://hsto.org/webt/ei/ou/jr/eioujrinheqzrn5hjeknh_sn_lu.jpeg)