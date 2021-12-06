# Performance Issue of Portrait Mode under X11
[Reference](https://www.reddit.com/r/SurfaceLinux/comments/q8devu/comment/hhsc3t8/?utm_source=share&utm_medium=web2x&context=3_), 
[Solution](https://askubuntu.com/questions/418398/tear-free-disabled-in-intel-graphics-tearing-in-xubuntu/469653#469653)

TearFree is disabled by default. To enable it, create the directory:
``` sh
sudo mkdir /etc/X11/xorg.conf.d/
```
Then add the following content to the file `/etc/X11/xorg.conf.d/20-intel.conf`
```
Section "Device"
   Identifier  "Intel Graphics"
   Driver      "intel"
   Option      "AccelMethod" "sna"
   Option      "TearFree" "true"
EndSection
```
