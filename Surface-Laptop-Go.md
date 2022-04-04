## Screen tearing when scrolling
Add `i915.enable_psr=0` to your kernel boot parameters. This will disable Intel PSR (Panel Self-Refresh) which will slightly increase power consumption, but get rid of scrolling artifacts on the Surface Laptop Go.

## Touchpad unresponsive when waking from hibernate
Not a great solution here is a systemd script that unloads and reloads the 'hid-multitouch' driver on hibernate wake, which fixes the issue.
```
[Unit]
Description=Run restart_touch.sh
#After=suspend.target
After=hibernate.target
#After=hybrid-sleep.target
[Service]
ExecStart=[insert path to restart script here]
[Install]
#WantedBy=suspend.target
WantedBy=hibernate.target
#WantedBy=hybrid-sleep.target
```
And here is the script to restart hid-multitouch
```
#!/bin/sh
sudo modprobe -r hid-multitouch && sudo modprobe hid-multitouch
```