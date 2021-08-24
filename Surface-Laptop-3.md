


### Using the Built-In Keyboard with Disk Encryption

You need to ensure that the following modules are included in the initramfs/initrd (e.g. by editing mkinitcpio.conf):

- `surface_aggregator`, `surface_aggregator_registry`, `surface_hid_core`, and `surface_hid`
- `pinctrl_amd` (only on the AMD/15" model)
- `intel_lpss` and `intel_lpss_pci` (only on the Intel/13" model)
- `8250_dw` (required for communication with the embedded controller)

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

### Atheros QCA6174 WiFi firmware

The upstream wifi firmware included in `linux-firmware` does not contain the necessary board data (see e.g. [this](https://lore.kernel.org/ath10k/226790d7-75d8-bac3-9991-d73fa5b7df5b@hansg.org/T/#u) linux mailing-list post). To fix this, you will have to replace the firmware. Installing the new firmware dramatically improves signal reception and wifi performance. This can be done in two ways:

We provide a workaround that does this for you in the `surface-ath10k-firmware-override` package. Simply installing this package and booting with a Surface kernel should fix any WiFi issues. If you're interested in the details, have a look at the [repository](https://github.com/linux-surface/ath10k-firmware-override) of the package.

Your second option is to manually replace and remove the existing board files:

    cp -r /lib/firmware/ath10k/QCA6174/ ~/
    sudo wget https://raw.githubusercontent.com/linux-surface/ath10k-firmware-override/main/board.bin -O /lib/firmware/ath10k/QCA6174/hw3.0/board.bin
    sudo wget https://github.com/kvalo/ath10k-firmware/raw/master/QCA6174/hw3.0/4.4.1/firmware-6.bin_WLAN.RM.4.4.1-00132-QCARMSWP-1 -O /lib/firmware/ath10k/QCA6174/hw3.0/firmware-6.bin

Reboot your machine for changes to take effect.

Note that the board file linked to is actually not the correct board file for the specific WiFi chip, but seems to work as well.
Once we have the correct board file we will update the link.

### Displaylink drivers (Kernel 5.4.x)
Considering the limited USBC ports on the surface laptop, you'll probably want to connect to a displaylink monitor.
* Install a 5.4.x kernel from [releases](https://github.com/linux-surface/linux-surface/releases)
* [Follow the instructions here to install displaylink-debian](https://github.com/AdnanHodzic/displaylink-debian)
* `sudo rm /etc/X11/xorg.conf.d/20-displaylink.conf`
* reboot


