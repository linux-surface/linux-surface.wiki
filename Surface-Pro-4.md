## Phantom/Ghost Touch Input
The package iptsd has an upstream bug which affects the Surface Pro 4, this can lead to phantom touch inputs which make it unusable. There is a work around mentioned in this [upstream issue](https://github.com/linux-surface/iptsd/issues/93) which is in `/etc/ipts.conf` the value `TouchThreshold = 50`. Try experimenting with lower values from 50 to get the touch input to be more responsive and consistent. As of writing this I 20 seems to be around the lowest safe.

``/etc/ipts.conf``
```
[Config]
TouchThreshold = 50
```

Be weary of testing for the lowest value that works can cause the phantom touch to come back and make it hard to edit this value. If this occurs you can get to tty while holding `Ctrl` + `Fn` + `Alt` + `F3` (sometimes you might have to try different F keys to find an open tty)

If this does not work or you want to disable touch input partially (via `/etc/ipts.conf` setting `DisableOnStylus` (at least for build from recent commit of iptsd Github repo) and `DisableOnPalm`/`BlockOnPalm`) or completely (via libinput configuration).

## More Resources
Additional information [in the article](https://habr.com/en/post/494210/) (in Russian).

![Microsoft Surface Pro 4 + Ubuntu](https://hsto.org/webt/ei/ou/jr/eioujrinheqzrn5hjeknh_sn_lu.jpeg)