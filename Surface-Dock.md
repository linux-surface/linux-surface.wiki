### TLP

The Surface Dock Ethernet (rtl8152) has problems with USB auto-suspend, causing hung tasks and via that connection timeouts. To avoid those issues, disable USB auto-supend for TLP by adding a new file `/etc/tlp.d/99-surface-dock.conf` with the following content:
```shell
# TPL configuration for Microsoft Surface Dock

# Ethernet/rtl8152 has problems with auto-suspend, blacklist it.
USB_BLACKLIST="045e:07c6"

```