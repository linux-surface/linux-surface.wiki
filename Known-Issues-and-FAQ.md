## mwifiex: wifi connection issues

### power_save

It's a known issue on Marvell PCIe 88W8897 chip that wifi power_save causes connection instability especially on 5GHz AP, then causes fw crashing (`Firmware wakeup failed`) eventually.

Firstly, check if your device is using a Marvell chip:

```bash
lsmod | grep -i mwifiex
```
If you get back any matches, your device is probably affected.

Since commit [linux-surface/kernel@7182ea0b4b5e9a](https://github.com/linux-surface/kernel/commit/7182ea0b4b5e9a089b5eef094501113b4556e4e4), power_save is disallowed by default. There have been many reports that configuring powr_save from userspace tools (e.g. via NetworkManager config file or udev rule) is not so solid. Now, no need to configure it manually.

To check if power_save is disabled:
```bash
# values should be zero
$ sudo cat /sys/kernel/debug/mwifiex/mlan0/debug | grep "ps_"
ps_mode=0x0 
ps_state=0x0
```

If you want to try to allow power_save, pass `allow_ps_mode=Y` parameter to the mwifiex driver. This only allows it to be enabled. To actually enable it, run `sudo iw dev $devname set power_save on` or by any other tools and check if it's actually enabled by `sudo cat /sys/kernel/debug/mwifiex/mlan0/debug | grep "ps_"`

### Disable bluetooth

If the connection is still unstable after disabling power_save, you can try to disable bluetooth. Either disable the functionality in the UEFI setup, disable it through your desktop environment, or use `bluetoothctl`:

```bash
$ bluetoothctl power off
```

After doing so, your connection stability should improve vastly. But you will loose bluetooth functionality. Not all devices and / or networks appear to have this issue, so check if it works for you with bluetooth enabled first.

## mwifiex: module crashing
### ASPM related issue

If you're sure that wifi power_save is disabled but the mwifiex module still crashes, try disabling some ASPM states on your wifi device. 

Reportedly,
- (@kitakar5525) S3 needs L1 disabled
- SP5 needs L1.2 (which is one of the L1 substates) disabled 
- SP6 needs only L0s disabled 
- (@kitakar5525) SB1 doesn't need any states disabled. However, interestingly, ignoring LTR values or resetting bridge of wifi suddenly started causing crashes.
- SB2 doesn't need any states disabled
- reported here before that SP3 also needs ASPM disabled. TODO(@kitakar5525): what exact state? if you know, edit here.
- ??? (add here about your device!)

<details><summary>Script-based method (which uses `setpci` internally): works with all versions of the kernel</summary>
<p>

The Linux Wireless wiki has a handy script to configure ASPM per device: https://wireless.wiki.kernel.org/en/users/documentation/aspm#enabling_aspm_with_enable_aspm
(I recommend reading the entire page)

Use that script to disable some ASPM states (unlike the original script purpose).
For example, `ROOT_COMPLEX` and `ENDPOINT` for Surface 3 are the following:
```bash
ROOT_COMPLEX="00:1c.0"
ENDPOINT="01:00.0"
```
You can use `lspci` to get those locations.
```bash
# on Surface 3
$ lspci -nnvt | grep "Marvell"
           +-1c.0-[01]----00.0  Marvell Technology Group Ltd. 88W8897 [AVASTAR] 802.11ac Wireless [11ab:2b38]
```
Also, set the `ASPM_SETTING` value as described in the script.

Note 1: as of 2020-05-17, the link to the script in the above link seems to be down. You can use Wayback Machine.
Note 2: You can't configure L1 substates by this method. You need to disable L1 to do so; its substates will be also disabled accordingly.

</p>
</details>

<details><summary>sysfs method: works with kernel 5.5 and later</summary>
<p>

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
(`l1_2` here means L1.2, and so is `l1_1`)

On my(@kitakar5525) S3, disabling ASPM L1 state is needed. So, write '0' to `link/l1_aspm`:
```bash
echo 0 | sudo tee /sys/bus/pci/drivers/mwifiex_pcie/0000:0?:00.0/link/l1_aspm
```

References:
- https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-bus-pci

</p>
</details>

**Note 1:** If you're going to disable ASPM L1 state, make sure to re-enable it before suspend (to achieve S0ix, longer battery life). (Reportedly, disabling L1 substates doesn't affect. Only L1 matters.)
**Note 2:** Those two methods don't persist across boots, so configure ASPM on every boot.

Link to issues for reference.
- https://github.com/jakeday/linux-surface/issues/456#issuecomment-550276156
- https://github.com/jakeday/linux-surface/issues/572#issuecomment-542115727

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

## No right-click in Gnome with Type Cover

Please install [Gnome Tweaks](https://wiki.gnome.org/Apps/Tweaks) via your distributions package manager.
Start Tweaks and select _Keyboard & Mouse_ in the side panel. Scroll down to _Mouse Click Emulation_ and select _Area_.

## General info about S0ix

You can check the S0ix achievement by one of the following:
- `sudo cat /sys/kernel/debug/pmc_core/slp_s0_residency_usec`
  (If your CPU is Core series)
- `sudo cat /sys/kernel/debug/pmc_atom/sleep_state`
  (If your CPU is earlier Atom series like Bay/Cherry Trail. In this case, check `S0I3` residency)
- `sudo cat /sys/kernel/debug/telemetry/s0ix_residency_usec`
   (If your CPU is Pentium series, I guess this works. If not, try the next one)
- `sudo cat /sys/devices/system/cpu/cpuidle/low_power_idle_system_residency_us`
  (CPU-independent, but may not exist below Skylake gen)

The value should be non-zero after suspend (s2idle) if your device entered S0ix.

Further info about S0ix on Linux from Intel:
- https://01.org/blogs/qwang59/2020/linux-s0ix-troubleshooting
