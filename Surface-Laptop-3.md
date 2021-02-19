


### Using the Built-In Keyboard with Disk Encryption

You need to ensure that the following modules are included in the initramfs/initrd (e.g. by editing mkinitcpio.conf):

- `surface_aggregator`, `surface_aggregator_registry`, `surface_hid_core`, and `surface_hid`
- `pinctrl_amd` (only on the AMD/15" model)
- `intel_lpss` and `intel_lpss_pci` (only on the Intel/13" model)
- `8250_dw` (required for communication with the embedded controller)

### Rebooting gets stuck at the Surface logo

Add `reboot=pci` to your kernel boot parameters. (This may no longer be necessary on 5.10).

### Hiss sound through speakers when headphones plugged in
`amixer -c 0 sset 'Auto-Mute Mode' Disabled && sudo alsactl store` [source](https://github.com/jakeday/linux-surface/issues/187) 

### Webcam

Test the webcam via `mpv --demuxer-lavf-format=video4linux2 --demuxer-lavf-o-set=input_format=mjpeg av://v4l2:/dev/video0` (video2 for the Windows Hello infrared camera)

It supports both YUV and MJPEG input formats, but while YUV is the default, only MJPEG is 720p.

## Intel

### iwlwifi: Direct firmware load for iwlwifi-QuQnj-b0-hr-b0-50.ucode failed with error -2

Verify you have this issue with `dmesg | grep 'Direct firmware'`

(Arch Linux: this patch is already applied to linux-firmware. Other: currently queued for upstream in iwlwifi/linux-firmware)

[Follow these steps](https://gitlab.com/emrose/xps13-7390_debian/issues/5#note_240886447) to add the missing firmware:

    git clone https://chromium.googlesource.com/chromiumos/third_party/linux-firmware chromiumos-linux-firmware
    cd chromiumos-linux-firmware
    sudo cp -v -R /lib/firmware /lib/firmware.old 
    sudo cp -v iwlwifi-* /lib/firmware/
    cd /lib/firmware
    sudo ln -s iwlwifi-Qu-c0-hr-b0-50.ucode iwlwifi-Qu-b0-hr-b0-50.ucode

## AMD

### WiFi firmware

The upstream wifi firmware included in `linux-firmware` is buggy. To fix networking, you have to replace the firmware (same steps as for Surface Go, same chip):

- Remove `/usr/lib/firmware/ath10k/QCA6174/board-2.bin`
- Replace `/usr/lib/firmware/ath10k/QCA6174/board.bin` with http://www.killernetworking.com/support/K1535_Debian/board.bin
- Create a file `/etc/modprobe.d/ath10k.conf` with `options ath10k_core skip_otp=y`.

Firmware installation procedure for Surface Laptop 3 (AMD) with Atheros QCA6174:

    cp -r /lib/firmware/ath10k/QCA6174/ ~/
    sudo wget http://www.killernetworking.com/support/K1535_Debian/board.bin -O /lib/firmware/ath10k/QCA6174/hw3.0/board.bin
    sudo wget https://github.com/kvalo/ath10k-firmware/raw/master/QCA6174/hw3.0/4.4.1/firmware-6.bin_WLAN.RM.4.4.1-00132-QCARMSWP-1 -O /lib/firmware/ath10k/QCA6174/hw3.0/firmware-6.bin
    sudo rm /lib/firmware/ath10k/QCA6174/hw3.0/board-2.bin

Reboot your machine for changes to take effect.

### Displaylink drivers (Kernel 5.4.x)
Considering the limited USBC ports on the surface laptop, you'll probably want to connect to a displaylink monitor.
* Install a 5.4.x kernel from [releases](https://github.com/linux-surface/linux-surface/releases)
* [Follow the instructions here to install displaylink-debian](https://github.com/AdnanHodzic/displaylink-debian)
* `sudo rm /etc/X11/xorg.conf.d/20-displaylink.conf`
* reboot


