## How to get touch working properly on Surface Pro 4 The definitive guide
The package iptsd has an upstream bug which affects the Surface Pro 4, this can lead to phantom touch inputs which make it unusable. There is a work around mentioned in this issue (https://github.com/linux-surface/linux-surface/issues/1046) which is in `/etc/iptsd.conf`.
You need to remove the # symbol from these commands in order to make them active:

InvertX = false

InvertY = false

Width = 0

Height = 0



CheckCone = true

CheckStability = true

DisableOnPalm = false

DisableOnStylus = false



Detection = advanced

TemporalWindow = 5

SizeMin = 0.3

SizeMax = 2.0

AspectMin = 1.0

AspectMax = 2.5

SizeThreshold = 0.1

PositionThresholdMin = 0.2

PositionThresholdMax = 2

DistanceThreshold = 1



Angle = 30

Distance = 5



PositionMinAmp = 50

 PositionMinMag = 2000

 PositionExp = -0.7

 ButtonMinMag = 1000

 FreqMinMag = 10000

The commands above are already edited but in your case you'll need to change these: change the 'Detection' command  to = advanced, the 'TemporalWindows' to = 5 and the 'SizeMin' to = 0.3. It should look something like this:[iptsd.conf.txt](https://github.com/linux-surface/linux-surface/files/10583100/iptsd.conf.txt)
Once done the touchscreen should be working correctly minus multitouch, unfortunately for now I haven't found any solution to that but expect updates to this wiki page once I or the community find out more


If this does not work or you want to disable touch input partially in`/etc/iptsd.conf` change `DisableOnStylus = false’ to true (at least for build from recent commit of iptsd Github repo) and same for `DisableOnPalm` or if you want to disable it completely you can do it via libinput configuration.

## More Resources
Additional information [in the article](https://habr.com/en/post/494210/) (in Russian).

![Microsoft Surface Pro 4 + Ubuntu](https://hsto.org/webt/ei/ou/jr/eioujrinheqzrn5hjeknh_sn_lu.jpeg)