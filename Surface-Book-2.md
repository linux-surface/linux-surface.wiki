### Supported Features
**Hardware**     |**Upstream**       |**linux-surface**
:---------------:|:-----------------:|:----------------:
Keyboard         | hid-generic       | hid-generic
Touchpad         | hid-multitouch    | hid-multitouch
Tablet Mode      | -                 | surface_sam
Touchscreen      | -                 | intel_ipts
Pen              | -                 | intel_ipts
WiFi             | mwifiex           | mwifiex ³
Bluetooth        | btusb             | btusb
Speakers         | snd_hda_intel     | snd_hda_intel
Buttons          | soc_button_array¹ | soc_button_array
SD Card Reader   | ✓                 | ✓
Suspend          | ✓²                | ✓
Hibernate        | ✓                 | ✓
S0ix             | -                 | ✓
Sensors          | iio-sensor-proxy  | iio-sensor-proxy
Battery Status   | -                 | surface_sam
Performance Modes| -                 | surface_sam
Dedicated GPU    | -                 | surface_sam
Cameras          | -                 | -

* ¹ requires linux 5.4+
* ² Technically, suspend works fine, but it is impossible to wake up
    the computer after it suspended, as the buttons don't work
    (before linux 5.4)
* ³ Wifi is known to be unreliable when bluetooth is enabled. A workaround is to disable bluetooth in the BIOS.

### FAQ
* **Q:** How to speed up detaching the keyboard after pressing the button?
  <br>
  **A:** Install the [surface-dtx-daemon](https://github.com/linux-surface/surface-dtx-daemon). See [here](https://github.com/linux-surface/surface-aggregator-module/wiki/Clipboard-Detachment-for-Surface-Book-2-and-3) for more information.

* **Q:** How do I use the discrete GPU?
  <br>
  **A:** Have a look at the [Surfae Aggregator Module Wiki](https://github.com/linux-surface/surface-aggregator-module/wiki/Discrete-GPU).

* **Q:** How do I prevent the dGPU from throttling?
  <br>
  **A:** Change the performance mode. Consult the [Surfae Aggregator Module Wiki](https://github.com/linux-surface/surface-aggregator-module/wiki/Performance-Modes) for details. Note: This only works when the AC is connected.