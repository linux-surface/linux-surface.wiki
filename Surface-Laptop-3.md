


### Using the Built-In Keyboard with Disk Encryption

See [[Disk Encryption|Disk-Encryption]].

### Rebooting gets stuck at the Surface logo

Add `reboot=pci` to your kernel boot parameters. (This may no longer be necessary on 5.10).

### Hiss sound through speakers when headphones plugged in
This issue has moved to [Known Issues and FAQ](https://github.com/linux-surface/linux-surface/wiki/Known-Issues-and-FAQ#speaker-noise-when-headphones-plugged-in).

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

### Displaylink drivers (Kernel 5.4.x)
Considering the limited USBC ports on the surface laptop, you'll probably want to connect to a displaylink monitor.
* Install a 5.4.x kernel from [releases](https://github.com/linux-surface/linux-surface/releases)
* [Follow the instructions here to install displaylink-debian](https://github.com/AdnanHodzic/displaylink-debian)
* `sudo rm /etc/X11/xorg.conf.d/20-displaylink.conf`
* reboot


