Can't resolve thermal issue (overheat) in PopOS 22.04. Fedora (KDE and Workstation) doesn't boot despite successful installation announcement. 

CachyOS (KDE - Wayland) works well with this custom kernel, although you will have to manually configure your rotation (`iio-sensor-proxy`), virtual keyboard (`maliit-keyboard`) and stylus (`xf86-input-wacom`). Unlike PopOS, although `thermald` wasn't installed, there wasn't any overheat, at least for now. 

Reference: https://wiki.archlinux.org/title/Tablet_PC