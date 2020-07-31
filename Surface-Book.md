### S0ix not working

take a look at https://github.com/jakeday/linux-surface/issues/554

### Controlling dGPU power state

With kernels v5.7.11/v4.19.135 and later, the power state of the discrete GPU can be controlled via ACPI calls. Specifically, with the `acpi_call-dkms` (Arch Linux) / `acpi-call-dkms` (Ubuntu) package installed, run
```sh
echo "\_SB.PCI0.RP05.HGON" | sudo tee /proc/acpi/call
```
to turn on the dGPU and
```sh
echo "\_SB.PCI0.RP05.HGOF" | sudo tee /proc/acpi/call
```
to turn off the dGPU. By default the dGPU is off, this is controlled by the firmware.

### (Upstream kernels below 5.3) NVMe SSD not working after second s2idle

<details><summary>click to expand</summary>
<p>

If you have Toshiba NVMe disk, you may need to disable D3 state of the disk to avoid SSD not working after second suspend (s2idle).
Fixes are available after upstream v5.3. Also linux-surface backported patches for v4.19, so if you use linux-surface kernel, this issue is already fixed on v4.19 kernels, too.

If you need to try upstream kernels below v5.3, I left note below. \
Check if your SSD is Toshiba one:
```bash
lspci -nn | grep -i toshiba
02:00.0 Non-Volatile memory controller [0108]: Toshiba America Info Systems NVMe Controller [1179:010f] (rev 01)

sudo smartctl -a /dev/nvme0 | grep -e "Model Number:" -e "Firmware Version:"
Model Number:                       THNSN5512GPU7 TOSHIBA
Firmware Version:                   57MS4109
```

If so, disable d3cold:
```bash
echo 0 | sudo tee "/sys/bus/pci/devices/0000:02:00.0/d3cold_allowed" # nvme is located at `02:00.0` on SB1
```

References: \
I found a similar issues on another NVMe disk:
- [196907 – [Regression] s2idle does not work with PC300 NVMe SK hynix 512GB - Dell XPS 13 9360](https://bugzilla.kernel.org/show_bug.cgi?id=196907)
- [199689 – s2idle does not work in Dell XPS 9370](https://bugzilla.kernel.org/show_bug.cgi?id=199689)

</p>
</details>

### (Upstream kernels) mwifiex: wifi not working after second s2idle

<details><summary>click to expand</summary>
<p>

As of writing, mwifiex will crash after second suspend (s2idle) on upstream kernels. This issue is fixed on linux-surface kernels. If you need to try upstream kernels, I left note below.

Disable d3cold on wifi:
```bash
echo 0 | sudo tee "/sys/bus/pci/devices/0000:03:00.0/d3cold_allowed" # wifi is located at `03:00.0` on SB1
```

</p>
</details>