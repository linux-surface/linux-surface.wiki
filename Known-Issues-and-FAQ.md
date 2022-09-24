## APT update fails on Ubuntu/Debian based distributions with "Error 401 Unauthorized"

This is a bug in APT, which mangles certain redirect URLs issued by GitHub's CDN (which hosts our releases).
The easiest solution is for you to update your distribution to a newer release.
Anything based on Ubuntu 21.04 and above (or comparable Debian versions) should work. 

Alternatively, a workaround can be found in https://github.com/linux-surface/linux-surface/issues/625.
In essence, this requires you to install a patched APT version via:
```sh
sudo add-apt-repository ppa:gpxbv/apt-urlfix
sudo apt-get update

sudo apt install apt
```

If the last command fails, try running
```
sudo apt install apt apt-utils
sudo apt update --fix-missing
sudo apt upgrade
```


## Speaker noise when headphones plugged in
When audio is played through the headphones the speakers of many devices start making hiss-sounds. The sound goes away a few seconds after the media has stopped.

### fix: disable 'auto-mute mode'
```bash
sudo amixer sset "Auto-Mute Mode" Disabled
```


## mwifiex: wifi connection issues

### power_save

_This should no longer be required._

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

Bluetooth and wireless coex should have been significantly improved in newer kernels.
However, bluetooth and wireless may still lead to subpar performance if used extensively and in parallel.

If the connection is still unstable after disabling power_save, you can try to disable bluetooth. Either disable the functionality in the UEFI setup, disable it through your desktop environment, or use `bluetoothctl`:

```bash
$ bluetoothctl power off
```

After doing so, your connection stability should improve vastly. But you will loose bluetooth functionality. Not all devices and / or networks appear to have this issue, so check if it works for you with bluetooth enabled first.

## mwifiex: module crashing

_This should no longer be required._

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
$ grep . /sys/bus/pci/drivers/mwifiex_pcie/*/link/*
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
echo 0 | sudo tee /sys/bus/pci/drivers/mwifiex_pcie/*/link/l1_aspm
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

## Sleep script

This is now largely unnecessary, but some issues like bluetooth spontaneously waking up your device can be worked around with a sleep script.

`/lib/systemd/system-sleep/sleep`
``` bash
#!/bin/sh

case $1 in
  pre)
    # Disable bluetooth if no device is connected
    if ps cax | grep bluetoothd && ! bluetoothctl info; then
      bluetoothctl power off
    fi

    ## If you have spontaneous wakeups, you may want to disable
    ## bluetooth completely, regardless if any devices are connected or not.
    ## Note that you may be required to re-connect your devices after resume
    ## if you choose this change.
    # if ps cax | grep bluetoothd; then
    #   bluetoothctl power off
    # fi
    ;;
  post)
    # Restart bluetooth
    if ps cax | grep bluetoothd; then
      bluetoothctl power on
    fi
    ;;
esac
```

## No right-click in Gnome with Type Cover

By default, using 2 fingers will trigger right-click and 3 middle-click. For a traditional right-click experience, run `gsettings set org.gnome.desktop.peripherals.touchpad click-method "areas"`. This can also be set from [GNOME Tweaks](https://wiki.gnome.org/Apps/Tweaks) (install via your distribution's package manager): under the _Keyboard & Mouse_ section, change _Mouse Click Emulation_ to _Area_.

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
