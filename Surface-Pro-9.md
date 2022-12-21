## Screen flickering
  To solve it:
  1. open `/etc/default/grub`
  2. add `i915.enable_psr=0` to `GRUB_CMDLINE_LINUX_DEFAULT`
  looks like: `GRUB_CMDLINE_LINUX_DEFAULT="i915.enable_psr=0"`

  ref: https://github.com/linux-surface/linux-surface/issues/862#issuecomment-1234634343

## Machine Power State/Operation
### Overall
- ACPI S4 (platform ACPI hibernation or regular hibernation) / S5 (ACPI shutdown or regular shutdown) don't work, ACPI rebooting and regular rebooting + Suspending is normal.
- S0ix operates normally but poor-power-saving on S0ix runtime screen-off.
### Shutdown
  - Symptoms: it sticks, the screen becomes totally black, but the light on usb device is still on, it doesn't respond to any keyboard input. If you left it like that, the next morning you'll find it pretty warm, like 50+ degrees. In this case, just hold the power button to force a power off. 
  - Workarounds: see in [here](https://github.com/linux-surface/linux-surface/wiki/Intel-12th-Generation-Devices-Issues#s5-acpi-shutdown-or-regular-shutdown-does-not-work)
### Hibernate
  - Symptoms: same as shutdown
  - Workarounds:
    - Setting hibernate mechanism in PM/init system to hibernate-then-reboot. (For systemd, you have to set `HibernateMode=reboot` in /etc/systemd/sleep.conf and then reboot)
    - Applied with shutdown workaround above, when system reboots after hibernate.

### S0ix
  the full log [s0ix.log](https://github.com/linux-surface/linux-surface/files/10014240/s0ix.log)
  `./s0ix-selftest-tool.sh -r off` shows:
  > Your system achieved the runtime PC10 state during Screen OFF,     
  > but the residency is too low and need to do the further debugging:   0.01%

  It passes the runtime-screen-off check but has a very low score. However, after command execution, there is always a ticking noise pulse near the charging port, that happens every second, if listen closely you can hear some white noise. Don't know if it does damage to the hardware, a reboot fixes this.