The laptop appears to be suffering from the issue described at https://github.com/linux-surface/linux-surface/wiki/Intel-12th-Generation-Devices-Issues#s5-acpi-shutdown-or-regular-shutdown-does-not-work

However, setting the `acpi_osi="Windows 2022"` kernel parameter seems to fix the problem. See the [kernel parameter docs](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html) for more information.

If using grub for booting, you can just add `acpi_osi=\"Windows 2022\"` at the end of the `GRUB_CMDLINE_LINUX` string. You need to update grub config afterwards with `sudo grub-mkconfig -o /boot/grub/grub.cfg` (replace `/boot/grub/grub.cfg` with the location of your grub config file).


***


Sometimes you might see that your laptop is overheating for no apparent reason. Inspecting `dmesg` would show a huge number of messages such as:
```
[ 2694.375230] ACPI Error: No handler or method for GPE 74, disabling event (20221020/evgpe-839)
[ 2694.375234] ACPI Error: No handler or method for GPE 75, disabling event (20221020/evgpe-839)
[ 2694.375239] ACPI Error: No handler or method for GPE 76, disabling event (20221020/evgpe-839)
[ 2694.375243] ACPI Error: No handler or method for GPE 77, disabling event (20221020/evgpe-839)
```

Setting kernel parameter `pci=hpiosize=0` seems to fix the issue. To configure it, follow the same steps as in setting `acpi_osi` as mentioned above. See the discussion at [this issue](https://github.com/linux-surface/linux-surface/issues/1082) for further information.

