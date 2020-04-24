## mwifiex: wifi connection issues

It's a known issue on Marvell PCIe 88W8897 chip that wifi power_save causes connection instability at least on 5GHz AP.
("connection instability" here means not crash, but networking stop, like ping not responding.)

Firstly, check if your device is using a Marvell chip:

```bash
lsmod | grep -i mwifiex
```
If you get back any matches, your device is probably affected.

After commit [linux-surface/kernel@264427b](https://github.com/linux-surface/kernel/commit/264427bb5816c913a1abab9de59639eec299d972#diff-b645af90396992a038c24ef0d70bd262), wifi power_save value is no longer automatically configured and you have to adjust it manually:

- If you use NetworkManager:
  create a file under `/etc/NetworkManager/conf.d/99-surface.conf` with the following contents:
  ```
  [connection]
  wifi.powersave = 2
  
  [device]
  wifi.scan-rand-mac-address=false
  ```

- If you don't use NetworkManager:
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

## mwifiex: module crashing
### ASPM related issue (S3, SP3, SP5, and ???)

If you are sure you have disabled wifi power_save but still mwifiex module crashes, try disabling some ASPM states for the wifi device.
At least disabling ASPM L1 state is needed for my(@kitakar5525) Surface 3.

Link to issues (including script to disable ASPM)
- https://github.com/jakeday/linux-surface/issues/456#issuecomment-550276156
- https://github.com/jakeday/linux-surface/issues/572#issuecomment-542115727

However, on my(@kitakar5525) SB1, there is no need to do so. We don't know yet why some devices need it disabled and some other devices don't need it disabled.

**Note:** if you're going to disable (some) ASPM states, make sure to re-enable before suspend (to achieve S0ix, longer battery life).

#### Script-based method (which uses `setpci` internally): works with all versions of the kernel
Take a look at those links to issues above.

#### sysfs method: works with kernel 5.5 and later
With kernel 5.5 and later, working with ASPM is much easier.

See ASPM state of wifi device:
```bash
# example: my(@kitakar5525) Surface 3 default values
$ grep . /sys/bus/pci/drivers/mwifiex_pcie/0000:0?:00.0/link/*
/sys/bus/pci/drivers/mwifiex_pcie/0000:01:00.0/link/clkpm:1
/sys/bus/pci/drivers/mwifiex_pcie/0000:01:00.0/link/l0s_aspm:1
/sys/bus/pci/drivers/mwifiex_pcie/0000:01:00.0/link/l1_1_aspm:1
/sys/bus/pci/drivers/mwifiex_pcie/0000:01:00.0/link/l1_1_pcipm:1
/sys/bus/pci/drivers/mwifiex_pcie/0000:01:00.0/link/l1_2_aspm:1
/sys/bus/pci/drivers/mwifiex_pcie/0000:01:00.0/link/l1_2_pcipm:1
/sys/bus/pci/drivers/mwifiex_pcie/0000:01:00.0/link/l1_aspm:1
```

On my(@kitakar5525) S3, disabling ASPM L1 state is needed. So, write '0' to `link/l1_aspm`:
```bash
echo 0 | sudo tee /sys/bus/pci/drivers/mwifiex_pcie/0000:0?:00.0/link/l1_aspm
```

References:
- https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-bus-pci

## Eraser doesn't work

Update to libinput 1.15.0 which [includes the fix](https://gitlab.freedesktop.org/libinput/libinput/commit/d20bbfa5cb56e8bc47da4a7a9ff8fe548514d2ac). You may have to manually build the package if it's not available yet for your distribution.

## Sleep script

This is now largely unnecessary, but some issues like IPTS not working after suspend (prior to 5.5 only) or bluetooth spontaneously waking up your device can be worked around with a sleep script.

`/lib/systemd/system-sleep/sleep`
``` bash
#!/bin/sh

case $1 in
  pre)    # unload the modules before going to sleep

    # Disable bluetooth if no device is connected
    if ps cax | grep bluetoothd && ! bluetoothctl info; then
      bluetoothctl power off
    fi

    ## Disable bluetooth regardless if devices are connected (see notes below)
    # if ps cax | grep bluetoothd; then
    #   bluetoothctl power off
    # fi

    ## IPTS: see notes below
    ## > Remove IPTS from ME side
    # modprobe -r ipts_surface
    # modprobe -r intel_ipts
    # modprobe -r mei_hdcp
    # modprobe -r mei_me
    # modprobe -r mei
    ## > Remove IPTS from i915 side
    # for i in $(find /sys/kernel/debug/dri -name i915_ipts_cleanup); do
    #   echo 1 > $i
    # done
    ;;
  post)   # re-load modules after resume
    ## IPTS: see notes below
    ## > Load IPTS from i915 side
    # for i in $(find /sys/kernel/debug/dri -name i915_ipts_init); do
    #   echo 1 > $i
    # done
    ## > Load IPTS from ME side
    # modprobe mei
    # modprobe mei_me
    # modprobe mei_hdcp
    # modprobe intel_ipts
    # modprobe ipts_surface

    # Restart bluetooth
    if ps cax | grep bluetoothd; then
      bluetoothctl power on
    fi
    ;;
esac

# Notes:
#
# - For IPTS, see
#   >  https://github.com/jakeday/linux-surface/issues/544#issuecomment-519126757
#   for an explanation/discussion. We do not unload/reload modules for now as
#   the IPTS drivers should be able to resume/suspend without this. If you
#   experience any issues on suspend/resume, please file an appropriate issue or
#   join the discussion linked above so that we can fix it. As a temporary
#   workaround, you may want to uncomment the IPTS-related lines above.
#
# - For bluetooth: If you have spontaneous wakeups, you may want to disable
#   bluetooth completely, regardless if any devices are connected or not, by
#   removing the `! bluetoothctl info;` part as indicated in the comment (e.g.
#   comment-out the original check and comment-in the one below). Note that you
#   may be required to re-connect your devices after resume if you choose this
#   change.
```

## v4.19: IPTS (touchscreen driver) stops working (SP4 and SB1)
### `no_feedback` parameter

*This section applies to IPTS driver on 4.19 LTS kernel (that uses GuC submission). Not applicable to IPTS driver on 5.4+ kernels (that avoids using GuC submission)*

The parameter `no_feedback` was introduced to fix touch input crashing *after some use* on some SP4/SB1.
Currently, the parameter is enabled (`no_feedback=1`) by default on SP4/SB1.

Later, it's reported that on some other SP4/SB1, enabling that parameter breaks touch input *immediately*.

If your touch input stops working with the default parameter value, try changing the value using the following commands:
```bash
sudo modprobe -r ipts_surface
sudo modprobe -r intel_ipts
sudo modprobe intel_ipts no_feedback=0 # or no_feedback=1
sudo modprobe ipts_surface
```

To make it permanent, take a look at archwiki (useful to other distribution users, of course!): https://wiki.archlinux.org/index.php/Kernel_module#Setting_module_options

So, a crash may happen in a different way (*after some use* or *immediately*) depending on some device setup difference, but we can't figure out the difference yet.

Link to issue:
- https://github.com/jakeday/linux-surface/issues/374

## v5.6+: Only single-touch OR stylus works

Unfortunately, the old IPTS driver does not work with the newer kernels, which forces us to implement a new driver.
This means that, at the moment and on the latest kernels, only either stylus or single-touch mode works.
If you want full touch and pen support, you should use the 4.19 LTS kernel for now.

By default, the new driver is in "stylus" mode.
You can switch between the two modes via the `singletouch` parameter, i.e. load the `ipts` module with `singletouch=y` to enable single-touch mode (e.g. run `sudo modprobe -r ipts && sudo modprobe ipts singletouch=y`).
You can permanently change the mode by creating a new file `/etc/modprobe.d/ipts.conf` and adding
```
options ipts singletouch=y
```
For a simple script to change the mode, have a look at https://gist.github.com/StollD/52383a9e67a2dc8738348a8fb926db42.