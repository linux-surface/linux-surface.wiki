### Type cover won't properly reattach when removed
_(This is an old workaround, please open an issue if it's no longer needed)_

Make a file under `/etc/udev/rules.d/99-surface.rules`:
```
# Type Cover Re-attach (SP4)
ACTION=="add", SUBSYSTEM=="usb", ATTRS{product}=="Surface Type Cover", RUN+="/sbin/modprobe -r i2c_hid && /sbin/modprobe i2c_hid"
```

This will restart the i2c_hid driver when attaching the cover, fixing the issue.