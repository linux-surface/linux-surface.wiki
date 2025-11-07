## Device does not boot the USB during installation

Follow the steps below to install

## Screen tearing when scrolling

Add `i915.enable_psr=0` to your kernel boot parameters. This will disable Intel PSR (Panel Self-Refresh) which will slightly increase power consumption, but get rid of scrolling artifacts on the Surface Laptop Go.


## Touchpad unresponsive when waking from hibernate

Not a great solution here is a systemd script that unloads and reloads the 'hid-multitouch' driver on hibernate wake, which fixes the issue.

First, add a script to reload the `hid-multitouch` module, with the contents below.
You can place this, for example, at `/usr/local/bin/reload-hid-multitouch.sh`.
```sh
#!/bin/sh
sudo modprobe -r hid-multitouch && sudo modprobe hid-multitouch
```
Do not forget to mark the script as executable (e.g. by running `chmod +x /usr/local/bin/reload-hid-multitouch.sh`).

Next, add a new file with the contents below under `/etc/systemd/system/` (e.g. `/etc/systemd/system/reload-hid-multitouch.service`).
If you have chosen a different path to store your script, change the `ExecStart` line accordingly.
```
[Unit]
Description=Run restart_touch.sh
#After=suspend.target
After=hibernate.target
#After=hybrid-sleep.target

[Service]
ExecStart=/usr/local/bin/reload-hid-multitouch.sh

[Install]
#WantedBy=suspend.target
WantedBy=hibernate.target
#WantedBy=hybrid-sleep.target
```

Finally, run `systemctl daemon-reload` to apply the changes. 
