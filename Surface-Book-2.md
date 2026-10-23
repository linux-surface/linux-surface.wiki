### Supported Features
**Hardware**     |**Upstream**       |**linux-surface**
:---------------:|:-----------------:|:----------------:
Keyboard         | hid-generic       | hid-generic
Touchpad         | hid-multitouch    | hid-multitouch
Tablet Mode      | -                 | surface_dtx
Touchscreen      | -                 | ipts
Pen              | -                 | ipts
WiFi             | mwifiex ³         | mwifiex ² ³
Bluetooth        | btusb             | btusb
Speakers         | snd_hda_intel     | snd_hda_intel
Buttons          | soc_button_array¹ | soc_button_array
SD Card Reader   | ✓                 | ✓
Suspend          | ✓                 | ✓
Hibernate        | ✓                 | ✓
S0ix             | -                 | ✓
Sensors          | iio-sensor-proxy  | iio-sensor-proxy
Battery Status   | -                 | surface_acpi_notify
Performance Modes| -                 | surface_perfmode
Dedicated GPU    | -                 | surface_hotplug
Cameras          | -                 | ✓

* ¹ requires linux 5.4+
* ² Wifi is known to be unreliable when bluetooth is enabled. A workaround is to disable bluetooth or use the 5GHz connection for wifi. Use WPA2 when connecting to such network as WPA3 is not supported on this wifi card.
* ³ On Arch linux, the `linux-firmware-marvell` package must also be installed for wifi support.

### thermald

To avoid hardware-based throttling when the CPU overheats, which can severely limit performance, effectively reducing the CPU frequency to 400MHz for a prolonged time until the CPU has cooled down again, `thermald` can be used. Via `thermald`, the CPU is throttled earlier but not as hard, similar to the behavior on Windows.

If your version of `thermald` supports the `--adaptive` switch it you don't need to configure it as it will load and parse the OEM configuration from ACPI. On older versions of `thermald` you can use the [`dptfxtract`](https://github.com/intel/dptfxtract) tool to automatically generate a configuration for `thermald`. 

A custom minimal `thermald` configuration for the Surface Book 2 can be found at [`contrib/thermald`](https://github.com/linux-surface/linux-surface/tree/master/contrib/thermald).

### FAQ
* **Q:** How to speed up detaching the keyboard after pressing the button?
  <br>
  **A:** Install the [surface-dtx-daemon](https://github.com/linux-surface/surface-dtx-daemon). See [here](https://github.com/linux-surface/surface-aggregator-module/wiki/Clipboard-Detachment-for-Surface-Book-2-and-3) for more information.

* **Q:** How do I use the discrete GPU?
  <br>
  **A:** Have a look at the [Surface Hotplug Wiki](https://github.com/linux-surface/surface-hotplug/wiki).

* **Q:** How do I prevent the dGPU from throttling?
  <br>
  **A:** Change the performance mode. Consult the [Surface Aggregator Module Wiki](https://github.com/linux-surface/surface-aggregator-module/wiki/Performance-Modes) for details. Note: This only works when the AC is connected.

### Fedora Atomic
**ALL** Fedora Atomic Desktops are broken on this laptop. They will hang during boot at the "Switch Root" stage. See [Bazzite Github Issue 3456](https://github.com/ublue-os/bazzite/issues/3456) for further details. Beware of nerd-talk. -Luki