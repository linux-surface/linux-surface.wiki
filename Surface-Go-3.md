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

# Issues and fixes for Fedora
If your tablet is not booting into Fedora, try disabling secure boot (despite the installation manual suggesting that this is not necessary) and try again.

If you are using the detachable keyboard, and a single tap isn't working, see [here](https://help.gnome.org/users/gnome-help/stable/mouse.html.en).

# LTE
To enable the LTE modem, follow the [instructions from the Go 2 wiki page](https://github.com/linux-surface/linux-surface/wiki/Surface-Go-2#enabling-the-lte-modem). For bidirectional SMS-capability, depending on your Distro and use-case, you might want to install ModemManager GUI (tested on Fedora 36, i3 8gb) (mmcli btw. worked only for receiving).