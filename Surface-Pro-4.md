## Phantom/Ghost Touch Input
The package iptsd has an upstream bug which affects the Surface Pro 4, this can lead to phantom touch inputs which make it unusable. There is a work around mentioned in this [upstream issue](https://github.com/linux-surface/iptsd/issues/93) which is in `/etc/ipts.conf` the value `TouchThreshold = 50`. Try experimenting with lower values from 50 to get the touch input to be more responsive and consistent. As of writing this I 20 seems to be around the lowest safe. To modify this file you’ll need to do it from terminal, type ‘sudo su —‘, this will give you root privileges, then type ‘sudo nano /etc/ipts.conf’, this will open the nano text editor in terminal, once you’re done making changes press ctrl+o to save the file, press space bar to confirm and press ctrl+x to exit.

``/etc/ipts.conf``
```
[Config]
TouchThreshold = 50
```

Be weary of testing for the lowest value that works can cause the phantom touch to come back and make it hard to edit this value. If this occurs you can get to tty while holding `Ctrl` + `Fn` + `Alt` + `F3` (sometimes you might have to try different F keys to find an open tty)

If this doesn’t work try this config mentioned in issue: https://github.com/linux-surface/linux-surface/issues/1046

[Config]

TouchThreshold = 50

StabilityThreshold = 0.55


[Touch]

CheckStability = true

DisableOnPalm = false

DisableOnStylus = false


[Contacts]

Detection = advanced

TemporalWindow = 5

SizeMin = 0.3

Erase everything in the ipts.conf file and replace it with this.

I found that after an update I was experiencing ghost touches again, I resolved this by uninstalling iptsd via terminal using ‘sudo apt remove iptsd’ for Ubuntu and distros based on it. Although after this multitouch doesn’t work anymore, single touch works better, with more precise inputs allowing better scrolling and being able to draw a continuous straight line in libreoffice draw. If you find the inputs too imprecise I’d recommend trying this.

If this does not work or you want to disable touch input partially in`/etc/ipts.conf` change `DisableOnStylus = false’ to true (at least for build from recent commit of iptsd Github repo) and same for `DisableOnPalm`/`BlockOnPalm’ or if you want to disable it completely you can do it via libinput configuration.

## More Resources
Additional information [in the article](https://habr.com/en/post/494210/) (in Russian).

![Microsoft Surface Pro 4 + Ubuntu](https://hsto.org/webt/ei/ou/jr/eioujrinheqzrn5hjeknh_sn_lu.jpeg)