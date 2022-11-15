### Screen flickering
  To solve it:
  1. open `/etc/default/grub`
  2. add `i915.enable_psr=0` to `GRUB_CMDLINE_LINUX_DEFAULT`
  looks like: `GRUB_CMDLINE_LINUX_DEFAULT="i915.enable_psr=0"`

  ref: https://github.com/linux-surface/linux-surface/issues/862#issuecomment-1234634343


### Shutdown / Hibernate / suspend / reboot
  1. shutdown / hibernate: it sticks, the screen becomes totally black, but the light on usb device is still on, it doesn't respond to any keyboard input. In this case, hold the power button to force a shutdown. 
  2. suspend: not work, it causes random behavior(sticks like screen off but still powered on, auto resume, totally powered off) 
  3. reboot: works fine

As a workaround, reboot to Windows and shutdown from it.

### S0ix
  `./s0ix-selftest-tool.sh -s` shows:
  > Congratulations! Your system achieved the deepest S0ix substate!

  `./s0ix-selftest-tool.sh -r on` shows:
  > Your system did not achieve the runtime PC10 during screen ON, 
  > but the runtime PC8 residency is available:71.13%

  `./s0ix-selftest-tool.sh -r off` shows:
  > Your system achieved the runtime PC10 state during Screen OFF,     
  > but the residency is too low and need to do the further debugging:   0.01%

  the full log [s0ix.log](https://github.com/linux-surface/linux-surface/files/10014240/s0ix.log)

