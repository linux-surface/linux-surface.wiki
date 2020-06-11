### WiFi firmware

The upstream wifi firmware included in `linux-firmware` is buggy. To fix networking, you have to replace the firmware:

- Remove `/usr/lib/firmware/ath10k/QCA6174/board-2.bin`
- Replace `/usr/lib/firmware/ath10k/QCA6174/board.bin` with http://www.killernetworking.com/support/K1535_Debian/board.bin
- Specify `options ath10k_core skip_otp=y` in `/etc/modprobe.d/ath10k.conf`

### LTE

See [[this page|Surface-Go-2#enabling-the-lte-modem]] for setup information.