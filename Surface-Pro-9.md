## Screen flickering
  To solve it:
  1. open `/etc/default/grub`
  2. add `i915.enable_psr=0` to `GRUB_CMDLINE_LINUX_DEFAULT`
  looks like: `GRUB_CMDLINE_LINUX_DEFAULT="i915.enable_psr=0"`

  ref: https://github.com/linux-surface/linux-surface/issues/862#issuecomment-1234634343

## Journald ACPI spamming after powered wake up from sleep
  To solve it:
  1. open `/etc/systemd/sleep.conf`
  2. add
```
[Sleep]
AllowSuspend=yes
AllowHibernation=no
AllowSuspendThenHibernate=no
AllowHybridSleep=no
```

Note: power consumption during sleep will increase when not hibernating at all, however it then wakes up reliably.

  ref: https://github.com/linux-surface/linux-surface/issues/1082#issuecomment-1462932564

## Machine Power State/Operation

### Overall
- S0ix operates normally but poor-power-saving on S0ix runtime screen-off.
- Shutdown should work properly with kernels v6.1.12-2 and later. If you experience any issues, please have a look at https://github.com/linux-surface/linux-surface/issues/1058 and leave a comment.
- For hibernation, you may have to set the hibernate mechanism in PM/init system to hibernate-then-reboot. (For systemd, you have to set `HibernateMode=reboot` in /etc/systemd/sleep.conf and then reboot)

### S0ix
  the full log [s0ix.log](https://github.com/linux-surface/linux-surface/files/10014240/s0ix.log)
  `./s0ix-selftest-tool.sh -r off` shows:
  > Your system achieved the runtime PC10 state during Screen OFF,     
  > but the residency is too low and need to do the further debugging:   0.01%

  It passes the runtime-screen-off check but has a very low score. However, after command execution, there is always a ticking noise pulse near the charging port, that happens every second, if listen closely you can hear some white noise. Don't know if it does damage to the hardware, a reboot fixes this.