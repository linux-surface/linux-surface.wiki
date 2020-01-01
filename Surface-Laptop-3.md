


### Using the Built-In Keyboard with Disk Encryption

You need to ensure that the following modules are included in the initramfs/initrd (e.g. by editing mkinitcpio.conf):

- `surface_sam_ssh`, `surface_sam_sid`, and `surface_sam_sid_vhf`
- `pinctrl_amd` (only on the AMD/15" model)
- `intel_lpss` and `intel_lpss_pci` (only on the Intel/13" model)
- `8250_dw` (required for communication with the embedded controller)

### Rebooting gets stuck at the Surface logo

Add `reboot=pci` to your kernel boot parameters.

### TLP / powertop settings

Blacklist `"PCI Device Intel Corporation Ice Lake-LP USB 3.1 xHCI Host"`, or touchpad / keyboard will stutter and drop input.

### Webcam

Test the webcam via `mpv av://v4l2:/dev/video0 --demuxer-lavf-format=video4linux2 --demuxer-lavf-o-set input_format=mjpeg` (video2 for the Windows Hello infrared camera)

It supports both YUV and MJPEG input formats, but while YUV is the default, only MJPEG is 720p.

## Intel

Make sure to install `intel-ucode` (or your distro's equivalent) for the latest CPU microcode updates.

### iwlwifi: Direct firmware load for iwlwifi-QuQnj-b0-hr-b0-50.ucode failed with error -2

(Arch: this patch is already applied to linux-firmware. Other: currently queued for upstream in iwlwifi/linux-firmware)

[Follow these steps](https://gitlab.com/emrose/xps13-7390_debian/issues/5#note_240886447) to add the missing firmware.

## AMD

Make sure to install `amd-ucode` (or your distro's equivalent) for the latest CPU microcode updates.

### WiFi firmware

The upstream wifi firmware included in `linux-firmware` is buggy. To fix networking, you have to replace the firmware (same steps as for Surface Go, same chip):

- Remove `/usr/lib/firmware/ath10k/QCA6174/board-2.bin`
- Replace `/usr/lib/firmware/ath10k/QCA6174/board.bin` with http://www.killernetworking.com/support/K1535_Debian/board.bin
- Specify `options ath10k_core skip_otp=y` in `/etc/modprobe.d/ath10k.conf`