Devices supported by linux-surface:
- [[Surface Book 1|Surface-Book]] (SB1)
- [[Surface Book 2|Surface-Book-2]] (SB2)
- [[Surface Book 3|Surface-Book-3]] (SB3)
- [[Surface Laptop Studio|Surface-Laptop-Studio]] (SLS)
- [[Surface Laptop 1|Surface-Laptop]] (SL1)
- [[Surface Laptop 2|Surface-Laptop-2]] (SL2)
- [[Surface Laptop 3|Surface-Laptop-3]] (SL3, SL3A = AMD, SL3I = Intel)
- [[Surface Laptop 4|Surface-Laptop-4]] (SL4, SL4A = AMD, SL4I = Intel)
- [[Surface Laptop 5|Surface-Laptop-5]] (SL5)
- [[Surface Laptop Go 1|Surface-Laptop-Go]] (SLG1)
- [[Surface Laptop Go 2|Surface-Laptop-Go-2]] (SLG2)
- [[Surface Laptop SE|Surface-Laptop-SE]] (SLSE)
- [[Surface Go 1|Surface-Go]] (SGO1)
- [[Surface Go 2|Surface-Go-2]] (SGO2)
- [[Surface Go 3|Surface-Go-3]] (SGO3)
- [[Surface 3|Surface-3]] (S3)
- [[Surface Pro 1|Surface-Pro-1]] (SP1)
- [[Surface Pro 2|Surface-Pro-2]] (SP2)
- [[Surface Pro 3|Surface-Pro-3]] (SP3)
- [[Surface Pro 4|Surface-Pro-4]] (SP4)
- [[Surface Pro (5th Gen / 2017)|Surface-Pro-5]] (SP5)
- [[Surface Pro 6|Surface-Pro-6]] (SP6)
- [[Surface Pro 7|Surface-Pro-7]] (SP7)
- [[Surface Pro 7+|Surface-Pro-7-plus]] (SP7+)
- [[Surface Pro 8|Surface-Pro-8]] (SP8)
- [[Surface Pro 9 (Intel)|Surface-Pro-9]] (SP9)
- [[Surface Dock|Surface-Dock]]

Unknown/Data needed:
- [[Surface Studio 1|Surface-Studio]]
- [[Surface Studio 2|Surface-Studio-2]]
- [[Surface Studio 2+|Surface-Studio-2p]]

Unsupported:
- Surface RT 1, Surface RT 2 (See [Open Surface RT]( https://openrt.gitbook.io/open-surfacert/) instead.)
- [[Surface Pro X|Surface-Pro-X]] (SPX) (see [here](https://github.com/linux-surface/surface-pro-x) and [here](https://github.com/Sonicadvance1/linux/issues/27) for ongoing work)
- [[Surface Pro 9 (ARM/SQ3)|Surface-Pro-9-SQ3]]


If your device is listed under "Unknown/Data needed" or not listed at all, feel free to help us out and have a look at providing us with some [diagnostic data](https://github.com/linux-surface/linux-surface/wiki/Testers-and-Contributing#support-for-new-devices).


## Feature Matrix

Not all features are supported equally on all devices. Please check the dedicated page for your device for more detailed information on the supported and not-supported features.

* `✓` - The feature is supported
* `?` - It is unknown whether the feature is supported. You are free to update it if you know
* `❌` - The feature is not supported and won't work
* `N/A` - The feature is not applicable to the device because it lacks the hardware for it.
* `🧪` - Experimental. The feature is supported by some experimental code.


### Surface Tablets

|**Hardware**     |**S3**|**SGO**|**SGO2**|**SGO3**|**SP1**|**SP2**|**SP3**|**SP4**|**SP5**|**SP6**|**SP7**|**SP7+**|**SP8**|**SP9(I)¹⁹**|
|:---------------:|:----:|:-----:|:------:|:------:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:------:|:-----:|:----------:|
|Keyboard         | ✓    | ✓     | ✓      | ✓      | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓      | ✓¹    | ✓¹         |
|Touchpad         | ✓    | ✓     | ✓      | ✓      | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓      | ✓¹    | ✓¹         |
|Tablet Mode      | ✓    | ✓     | ✓      | ✓      | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓      | ✓     | ✓¹         |
|Touchscreen      | ✓⁵   | ✓     | ✓      | ✓      | ✓     | ✓     | ✓     | ✓¹    | ✓¹    | ✓¹    | ✓⁶    | ✓¹³    | ✓¹³   | ✓¹³        |
|Pen              | ✓⁵   | ✓     | ✓      | ✓      | ✓     | ✓     | ✓     | ✓¹    | ✓¹    | ✓¹    | 🧪¹⁴  | 🧪¹⁴   | 🧪¹⁴  | 🧪¹⁴        |
|WiFi             | ✓    | ✓     | ✓      | ✓      | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓      | ✓     | ✓          |
|LTE              | ✓⁵   | ✓⁷    | ✓⁷     | ✓⁷     | N/A   | N/A   | N/A   | N/A   | ✓⁷    | N/A   | N/A   | ✓      | ✓     | N/A        |
|Bluetooth        | ✓¹⁵  | ✓     | ✓      | ✓      | ✓     | ✓     | ✓¹⁵   | ✓¹⁵   | ✓¹⁵   | ✓¹⁵   | ✓     | ✓      | ✓     | ✓          |
|Speakers         | ✓⁵   | ✓     | ✓      | ✓      | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓      | ✓     | ✓          |
|Buttons          | ✓    | ✓     | ✓      | ✓¹     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓²    | ✓²     | ✓     | ✓¹         |
|SD Card Reader   | ✓    | ✓     | ✓      | ✓      | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓      | N/A   | N/A        |
|Suspend          | ✓    | ✓     | ✓      | ✓      | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓      | ✓     | ✓        |
|Hibernate        | ✓¹   | ✓     | ?      | ❌     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓      | ?     | ✓¹⁹       |
|S0ix³            | ✓    | ?     | ✓      | ✓      | N/A   | N/A   | ✓     | ✓     | ✓     | ✓     | ✓     | ?      | ✓     | ✓²¹        |
|Sensors          | ✓    | ✓     | ✓      | ✓      | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ?      | ✓¹⁷   | ?          |
|Battery Status   | ✓⁵   | ✓     | ✓      | ✓¹     | ✓     | ✓     | ✓     | ✓     | ✓⁸    | ✓⁸    | ✓⁹    | ✓⁹     | ✓⁹    | ✓⁹         |
|Performance Modes| ❌   | ❌    | ❌     | ✓      | ❌    | ❌    | ❌    | ❌    | ✓⁹    | ✓⁹    | ✓⁹    | ✓⁹     | ✓⁹    | ✓⁹         |
|Cameras          | ❌   | ¹⁰    | ¹⁰     | ¹⁰/²²  | ✓     | ✓     | ✓     | ¹⁰    | ¹⁰    | ¹⁰    | ❌    | ❌     | ❌    | ❌         |


### Surface Books and Surface Laptop Studio

|**Hardware**     |**SB**|**SB2**|**SB3**|**SLS**|
|:---------------:|:----:|:-----:|:-----:|:-----:|
|Keyboard         | ✓    | ✓     | ✓⁹    | ✓⁹    |
|Touchpad         | ✓    | ✓     | ✓⁹    | ✓¹²   |
|Tablet Mode      | ✓    | ✓     | ✓     | ✓¹⁶    |
|Touchscreen      | ✓¹   | ✓¹    | ✓⁶    | ✓¹³   |
|Pen              | ✓¹   | ✓¹    | ❌     |  🧪¹⁴  |
|WiFi             | ✓    | ✓     | ✓     | ✓     |
|Bluetooth        | ✓¹⁵  | ✓¹⁵   | ✓     | ✓     |
|Speakers         | ✓    | ✓     | ✓     | ✓     |
|Buttons          | ✓    | ✓     | ✓     | ✓     |
|SD Card Reader   | ✓    | ✓     | ✓     | N/A   |
|Suspend          | ✓    | ✓     | ✓     | ✓     |
|Hibernate        | ✓    | ✓     | ✓     | ✓     |
|S0ix ³           | ?    | ✓¹    | ?     | ✓     |
|Sensors          | ✓    | ✓     | ?     | ✓     |
|Battery Status   | ✓    | ✓⁸    | ✓⁹    | ✓⁹    |
|Performance Modes| ❌    | ✓⁸    | ✓⁹    | ✓⁹    |
|Dedicated GPU    | ✓¹   | ✓⁹    | ✓⁹    | ✓     |
|Cameras          | ¹⁰   | ¹⁰    | ❌     | ✓     |


### Surface Laptops

|**Hardware**     |**SL**|**SL2**|**SL3(A)**|**SL3(I)**|**SL4(A)** |**SL4(I)**|**SL5¹⁹**|**SLG**|**SLG2**|**SLSE**|
|:---------------:|:----:|:-----:|:--------:|:--------:|:---------:|:--------:|:-------:|:-----:|:------:|:------:|
|Keyboard         | ✓⁹   | ✓⁹    | ✓⁹       | ✓⁹       | ✓⁹        | ✓⁹       | ✓²⁰     | ✓     | ✓      | ✓      |
|Touchpad         | ✓⁹   | ✓⁹    | ✓⁹       | ✓⁹       | ✓⁹        | ✓⁹       | ✓²⁰     | ✓     | ✓      | ✓      |
|Touchscreen      | ✓¹   | ✓¹    | ❌        | ✓⁶       | ❌         | ✓¹³      | ?     | ✓     | ✓      | N/A    |
|Pen              | ✓¹   | ✓¹    | ❌        | ❌        | ❌         | 🧪¹⁴      | ?     | N/A   | N/A    | N/A    |
|WiFi             | ✓    | ✓     | ✓        | ✓        | ✓         | ✓        | ?     | ✓     | ✓      | ✓      |
|Bluetooth        | ✓¹⁵  | ✓¹⁵   | ✓        | ✓        | ✓         | ✓        | ?     | ✓     | ✓      | ✓      |
|Speakers         | ✓    | ✓     | ✓        | ✓        | ✓         | ✓        | ?     | ✓     | ✓      | ✓      |
|Buttons          | ✓    | ✓     | ✓²       | ✓²       | ✓¹        | ✓¹       | ?     | ✓     | ✓      | ✓      |
|Suspend          | ✓    | ✓     | ⁴        | ✓        | ?         | ?        | ¹⁹    | ✓     | ✓      | ✓      |
|Hibernate        | ✓    | ✓     | ✓        | ✓        | ?         | ?        | ?     | ✓     | ✓      | ✓      |
|S0ix³            | ✓    | ✓     | ✓        | ✓        | ✓¹¹       | ?        | ?     | ✓     | ✓      | ?      |
|Sensors          | ✓    | ✓     | ✓        | ❌        | ✓         | ?        | ?     | ✓     | ✓      | ✓      |
|Battery Status   | ✓⁸   | ✓⁸    | ✓⁹       | ✓⁹       | ✓⁹        | ✓⁹       | ✓     | ✓⁹    | ✓¹⁸    | ✓      |
|Performance Modes| ✓⁸   | ✓⁸    | ✓⁹       | ✓⁹       | ✓⁹        | ✓⁹       | ✓²⁰     | ✓⁹    | ✓¹⁸    | ?      |
|Cameras          | ❌    | ❌     | ✓        | ✓        | ✓         | ✓        | ✓     | ✓     | ✓      | ✓      |

* ¹ Requires linux-surface kernel
* ² Requires linux 5.4+ (including ubuntu 20.04+ (Not sure what Linux version earlier versions of Ubuntu use))
* ³ Also called "Modern Standby" / "Connected Standby"
* ⁴ [Suspends, but only wakes up from external keyboard](https://github.com/archseer/arch-linux-surface/issues/4)
* ⁵ Visit Surface 3 page for details: [Surface 3](Surface-3)
* ⁶ Requires linux-surface kernel 5.5+ for singletouch, look at ¹⁴ for experimental multitouch support
* ⁷ See [[this page|Surface-Go-2#enabling-the-lte-modem]] for setup information
* ⁸ Requires linux 5.12+ or linux-surface kernel
* ⁹ Requires linux 5.13+ or linux-surface kernel
* ¹⁰ [Camera Work in Progress](https://github.com/linux-surface/linux-surface/wiki/Camera-Support)
* ¹¹ Partially working with additional patches [#458](https://github.com/linux-surface/linux-surface/issues/458)
* ¹² Requires quirk for libinput. See [this](https://github.com/linux-surface/linux-surface/wiki/Surface-Laptop-Studio#touchpad-quirks) wiki entry for details.
* ¹³ Requires ithc driver: https://github.com/quo/ithc-linux, for multitouch see ¹⁴.
* ¹⁴ Experimental , at this moment required compiled daemon from linux-surface/iptsd GitHub (the official package manager repository of linux-surface does not contains the change yet, so you have to compile or get the file from GitHub Action)
  * For device that not marked for used with ithc driver: the related driver "itps" have to recompile from the repo linux-surface/intel-precise-touch at this moment.
* ¹⁵ Marvell Wi-Fi/Bluetooth chip has a firmware bug where system powersaving is prohibited if any Bluetooth Low Energy devices are paired (yes: paired, not connected). For best battery life, make sure not to pair any BT LE devices (that includes the Surface Pen).
* ¹⁶ Requires linux-surface kernel >=5.18.4
* ¹⁷ Requires linux-surface kernel >=5.18.7
* ¹⁸ Requires linux-surface kernel >=5.18.10
* ¹⁹ For Intel 12th generation devices that has problem that seem to be affected across that Intel generation of Surface devices, see device specified and "Intel 12th Generation Devices Issues" wiki page for more information:
  * ACPI shutdown does not work. For shutdown, you have to using another supported OS/system (ex. EDK Shell / Windows) to perform shutdown instead.
  * (SP9) ACPI Platform Hibernation does not work.
  * (SP9) For hibernation, you can using reboot as hibernation mode (`/sys/power/disk` OR `HibernateMode` in systemd's sleep.conf), and then perform shutdown given below.
  * (SL5) Suspend is buggy
  * (SL5) not fully tested on the existed SP9 issues at this moment, if there any issues that not mentioned in "Surface Laptop 5" wiki page, you could see the workaround and information on page "Surface Pro 9 (Intel)".
* ²⁰ Requires linux-surface kernel >=6.0.8-3
* ²¹ s0ix performance is poor on Runtime Screen Off (tested by [S0ixSelftestTool](https://github.com/intel/S0ixSelftestTool))
* ²² only specific camera works:
 - Surface Go 3: Front and Rear

## Features provided by the Surface Aggregator Module

Some features provided by the Surface Aggregator Module (specifically faster clipboard detachment, discrete GPU power control on SB2/SB3, and performance modes) may need additional configuration.
For a documentation of those features and how to use them, please have a look at the [Surface Aggregator Module Wiki](https://github.com/linux-surface/surface-aggregator-module/wiki/Features#additional-information-for-features).