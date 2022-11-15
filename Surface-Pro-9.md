### Screen flickering
To solve it:
1. open `/etc/default/grub`
2. add `i915.enable_psr=0` to `GRUB_CMDLINE_LINUX_DEFAULT`
looks like: `GRUB_CMDLINE_LINUX_DEFAULT="i915.enable_psr=0"`

ref: https://github.com/linux-surface/linux-surface/issues/862#issuecomment-1234634343


### Shutdown / Hibernate / suspend / reboot
1. shutdown / hibernate: it sticks, the screen becomes totally black, but the light on usb device is still on, it doesn't respond to any keyboard input. In this case, hold the power button to force a shutdown. 
2. suspend: not work, it causes random behavior(sticks, auto resume, shutdown) 
3. reboot: works fine

As a workaround, reboot to Windows and shutdown from it.
