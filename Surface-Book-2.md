### Supported Features
**Hardware**     |**Upstream**       |**linux-surface**
:---------------:|:-----------------:|:----------------:
Keyboard         | hid-generic       | hid-generic
Touchpad         | hid-multitouch    | hid-multitouch
Tablet Mode      | -                 | surface_dtx
Touchscreen      | -                 | ipts
Pen              | -                 | ipts
WiFi             | mwifiex           | mwifiex ²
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
Cameras          | -                 | -

* ¹ requires linux 5.4+
* ² Wifi is known to be unreliable when bluetooth is enabled. A workaround is to disable bluetooth in the BIOS.

### thermald

To avoid hardware-based throttling when the CPU overheats, which can severely limit performance, effectively reducing the CPU frequency to 400MHz for a prolonged time until the CPU has cooled down again, `thermald` can be used. Via `thermald`, the CPU is throttled earlier but not as hard, similar to the behavior on Windows.

If your version of `thermald` supports the `--adaptive` switch it you don't need to configure it as it will load and parse the OEM configuration from ACPI. On older versions of `thermald` you can use the [`dptfxtract`](https://github.com/intel/dptfxtract) tool to automatically generate a configuration for `thermald`. 

A custom minimal `thermald` configuration for the Surface Book 2, with the goal of keeping the maximum sustained CPU temperature at about 65°C, can be obtained with the following two files:
- `/etc/thermald/thermal-conf.xml`:
  ```xml
  <?xml version="1.0"?>
  <ThermalConfiguration>
     <Platform>
        <Name>Intel Powered Laptop</Name>
        <ProductName>*</ProductName>
        <Preference>QUIET</Preference>
        <ThermalZones>
           <ThermalZone>
              <Type>cpu</Type>
              <TripPoints>
                 <TripPoint>
                    <SensorType>x86_pkg_temp</SensorType>
                    <Temperature>65000</Temperature>
                    <type>passive</type>
                    <ControlType>SEQUENTIAL</ControlType>
                    <CoolingDevice>
                       <index>1</index>
                       <type>rapl_controller</type>
                       <influence>100</influence>
                       <SamplingPeriod>5</SamplingPeriod>
                    </CoolingDevice>
                 </TripPoint>
              </TripPoints>
           </ThermalZone>
        </ThermalZones>
     </Platform>
  </ThermalConfiguration>
  ```
- `/etc/thermald/thermal-cpu-cdev-order.xml`:
  ```xml
  <CoolingDeviceOrder>
      <!-- Specify Cooling device order -->
      <CoolingDevice>rapl_controller</CoolingDevice>
      <CoolingDevice>intel_pstate</CoolingDevice>
      <CoolingDevice>intel_powerclamp</CoolingDevice>
      <CoolingDevice>cpufreq</CoolingDevice>
      <CoolingDevice>Processor</CoolingDevice>
  </CoolingDeviceOrder>
  ```
See the [man pages](http://manpages.ubuntu.com/manpages/trusty/man5/thermal-conf.xml.5.html) for more info on how to configure thermald.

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