## mwifiex: wifi connection issues

It's a known issue on Marvell PCIe 88W8897 chip that wifi power_save causes connection instability at least on 5GHz AP.
("connection instability" here means not crash, but networking stop, like ping not responding.)

Firstly, check if your device is using a Marvell chip:

```bash
lsmod | grep -i mwifiex
```
If you get back any matches, your device is probably affected.

After commit [linux-surface/kernel@264427b](https://github.com/linux-surface/kernel/commit/264427bb5816c913a1abab9de59639eec299d972#diff-b645af90396992a038c24ef0d70bd262), wifi power_save value is no longer automatically configured and you have to adjust it manually:

- [The power_save mode is already disabled by a config file](https://github.com/linux-surface/linux-surface/blob/master/root/etc/NetworkManager/conf.d/99-surface.conf) if you use NetworkManager.

- You need to disable wifi power_save manually if you don't use NetworkManager:
  ```bash
  # run command like this to disable wifi powersave after startup/suspend
  sudo iw dev mlan0 set power_save off
  ```

  To automate this, create a udev rule. Make a file under `/etc/udev/rules.d/81-marvell-wifi-powersave-off.rules` with following contents:
  ```bash
  # https://wiki.archlinux.org/index.php/Power_management#Network_interfaces
  ACTION=="add", SUBSYSTEM=="net", KERNEL=="mlan*", RUN+="/usr/bin/iw dev $name set power_save off"
  ```
  (Assuming that marvell wifi device name is `mlan0` and iw executable is located under `/usr/bin/`)

## Eraser doesn't work

Update to libinput 1.15.0 which [includes the fix](https://gitlab.freedesktop.org/libinput/libinput/commit/d20bbfa5cb56e8bc47da4a7a9ff8fe548514d2ac). You may have to manually build the package if it's not available yet for your distribution.