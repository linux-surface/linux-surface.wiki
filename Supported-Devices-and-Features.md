Devices supported by linux-surface:
* [Surface Book](Surface-Book) (SB)
* [Surface Book 2](Surface-Book-2) (SB2)
* [Surface Book 3](Surface-Book-3) (SB3)
* [Surface 3](Surface-3) (S3)
* [Surface Go](Surface-Go) (SGO)
* [Surface Go 2](Surface-Go-2) (SGO2)
* [Surface Laptop](Surface-Laptop) (SL)
* [Surface Laptop 2](Surface-Laptop-2) (SL2)
* [Surface Laptop 3](Surface-Laptop-3) (SL3, SL3A = AMD, SL3I = Intel)
* [Surface Laptop Go]() (SLG)
* [Surface Pro 1](Surface-Pro-1) (SP1)
* [Surface Pro 2](Surface-Pro-1) (SP2)
* [Surface Pro 3](Surface-Pro-3) (SP3)
* [Surface Pro 4](Surface-Pro-4) (SP4)
* [Surface Pro 5 / 2017](Surface-Pro-5) (SP5)
* [Surface Pro 6](Surface-Pro-6) (SP6)
* [Surface Pro 7](Surface-Pro-7) (SP7)

Unsupported:
* Surface RT 1 (UEFI Secure Boot can be disabled, but so far, only a partially functional GRUB package has been ported to this specific NVidia Tegra 3 SoC. I wouldn't expect anything coming for it soon.)
* Surface RT 2 (UEFI Secure Boot can be disabled, but so far, only a partially functional GRUB package has been ported to this specific NVidia Tegra 4 SoC. I wouldn't expect anything coming for it soon.)
* [Surface Pro X](Surface-Pro-X) (SPX) ([see here](https://github.com/Sonicadvance1/linux/issues/27) for ongoing work) 

## Feature Matrix
Not all features are supported equally on all devices. Please check the dedicated page for your device for more detailed information on the supported and not-supported features.

* `✓` - The feature is supported
* `?` - It is unknown whether the feature is supported. You are free to update it if you know
* `❌` - The feature is not supported and won't work
* `N/A` - The feature is not applicable to the device because it lacks the hardware for it.

|**Hardware**     |**SB**|**SB2**|**SB3**|**S3**|**SGO**|**SGO2**|**SL**|**SL2**|**SL3(A)**|**SL3(I)**|**SP1**|**SP2**|**SP3**|**SP4**|**SP5**|**SP6**|**SP7**|**SLG**|
|:---------------:|:----:|:-----:|:-----:|:----:|:-----:|:-----:|:----:|:-----:|:--------:|:--------:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:----:|
|Keyboard         | ✓    | ✓     | ✓¹    | ✓    | ✓     | ✓     | ✓    | ✓¹    | ✓¹       | ✓¹       | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓    |
|Touchpad         | ✓    | ✓     | ✓¹    | ✓    | ✓     | ✓     | ✓    | ✓¹    | ✓¹       | ✓¹       | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓    |
|Tablet Mode      | ✓    | ✓     | ✓     | ✓    | ✓     | ✓     | N/A  | N/A   | N/A      | N/A      | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | N/A    |
|Touchscreen      | ✓¹   | ✓¹    | ✓⁶    | ✓⁵   | ✓     | ✓     | ✓¹   | ✓¹    | ❌       | ✓⁶       | ✓     | ✓     | ✓     | ✓¹    | ✓¹    | ✓¹    | ✓⁶    | ❌    |
|Pen              | ✓¹   | ✓¹    | ❌     | ✓⁵   | ✓     | ✓     | ✓¹   | ✓¹    | ❌       | ❌      | ✓     | ✓     | ✓     | ✓¹    | ✓¹    | ✓¹    | ❌    | N/A    |
|WiFi             | ✓    | ✓     | ✓     | ✓    | ✓     | ✓     | ✓    | ✓     | ✓        | ✓        | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓    |
|LTE              | N/A  | N/A   | N/A   | ?⁵   | ✓⁷    | ✓⁷    | N/A  | N/A   | N/A      | N/A      | N/A   | N/A   | N/A   | N/A   | ✓⁷    | N/A   | N/A   | N/A    |
|Bluetooth        | ✓    | ✓     | ✓     | ✓    | ✓     | ✓     | ✓    | ✓     | ✓        | ✓        | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓    |
|Speakers         | ✓    | ✓     | ✓     | ✓⁵   | ✓    | ✓      | ✓    | ✓     | ✓        | ✓        | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓    |
|Buttons          | ✓    | ✓     | ✓     | ✓    | ✓     | ✓     | ✓    | ✓     | ✓²       | ✓²       | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓²    | ?    |
|SD Card Reader   | ✓    | ✓     | ✓     | ✓    | ✓     | ✓     | N/A  | N/A   | N/A      | N/A      | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | N/A    |
|Suspend          | ✓    | ✓     | ✓     | ✓    | ✓     | ✓     | ✓    | ✓     | ⁴        | ✓        | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓    |
|Hibernate        | ✓    | ✓     | ✓     | ?    | ✓     | ✓¹    | ✓    | ✓     | ✓        | ✓        | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ?    |
|S0ix ³           | ?    | ✓¹    | ?     | ✓    | ?     | ✓     | ✓    | ✓     | ✓        | ✓        | N/A   | N/A   | ✓     | ?     | ✓     | ✓     | ?     | ?    |
|Sensors          | ✓    | ✓     | ?     | ✓    | ✓     | ✓     | ✓    | ✓     | ✓        | ❌       | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ?     | ?    |
|Battery Status   | ✓    | ✓¹    | ✓¹    | ✓⁵   | ✓     | ✓     | ✓¹   | ✓¹    | ✓¹       | ✓¹       | ✓     | ✓     | ✓     | ✓     | ✓¹    | ✓¹    | ✓¹    | ❌    |
|Performance Modes| ❌    | ✓¹    | ✓¹    | ❌   | ❌     | ?     | ?    | ?     | ✓¹       | ✓¹       | ❌     | ❌     | ❌    | ❌    | ✓¹    | ✓¹    | ✓¹    | ?    |
|Dedicated GPU    | ✓¹   | ✓¹    | ✓¹    | N/A  | N/A   | N/A  | N/A  | N/A   | N/A      | N/A      | N/A   | N/A   | N/A   | N/A   | N/A   | N/A   | N/A   | N/A    |
|Cameras          | ❌   | ❌    | ❌     | ❌   | ❌    | ❌     | ❌   | ❌    | ✓        | ✓        | ✓     | ✓     | ✓     | ❌    | ❌    | ❌    | ❌    | ?    |

* ¹ Requires linux-surface kernel
* ² Requires linux 5.4+
* ³ Also called "Modern Standby" / "Connected Standby"
* ⁴ [Suspends, but only wakes up from external keyboard](https://github.com/archseer/arch-linux-surface/issues/4)
* ⁵ Visit Surface 3 page for details: [Surface 3](Surface-3)
* ⁶ Requires linux-surface kernel 5.5+ (singletouch only)
* ⁷ See [[this page|Surface-Go-2#enabling-the-lte-modem]] for setup information


## Features provided by the Surface Aggregator Module

Some features provided by the Surface Aggregator Module (specifically faster clipboard detachment, discrete GPU power control on SB2/SB3, and performance modes) may need additional configuration.
For a documentation of those features and how to use them, please have a look at the [Surface Aggregator Module Wiki](https://github.com/linux-surface/surface-aggregator-module/wiki/Features#additional-information-for-features).