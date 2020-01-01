There are multiple devices supported by linux-surface:
* [Surface Book](Surface-Book) (SB)
* [Surface Book 2](Surface-Book-2) (SB2)
* [Surface Go](Surface-Go) (SGO)
* [Surface Laptop](Surface-Laptop) (SL)
* [Surface Laptop 2](Surface-Laptop-2) (SL2)
* [Surface Laptop 3](Surface-Laptop-3) (SL3)
* [Surface Pro 3](Surface-Pro-3) (SP3)
* [Surface Pro 4](Surface-Pro-4) (SP4)
* [Surface Pro 5 / 2017](Surface-Pro-5) (SP5)
* [Surface Pro 6](Surface-Pro-6) (SP6)
* [Surface Pro 7](Surface-Pro-7) (SP7)

## Feature Matrix
Not all features are supported equally on all devices. Please check the dedicated page for your device for more detailed information on the supported and not-supported features.

* `✓` - The feature is supported
* `?` - It is unknown whether the feature is supported. You are free to update it if you know
* `-` - The feature is not supported and won't work
* `N/A` - The feature is not applicable to the device because it lacks the hardware for it.

[](Make sure to edit the collapsed table at the bottom when editing this table.)
[](Possibly worth it to split the SL3 into 13"/15" columns - different wifi cards (15" requires a different board.bin); suspend currently is a mess on the 15")

**Hardware**     |**SB**|**SB2**|**SGO**|**SL**|**SL2**|**SL3**|**SP3**|**SP4**|**SP5**|**SP6**|**SP7**
:---------------:|:----:|:-----:|:-----:|:----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:
Keyboard         | ✓    | ✓     | ✓     | ✓    | ✓¹    | ✓¹    | ✓     | ✓     | ✓     | ✓     | ✓
Touchpad         | ✓    | ✓     | ✓     | ✓    | ✓¹    | ✓¹    | ✓     | ✓     | ✓     | ✓     | ✓
Tablet Mode      | ✓    | ✓     | ✓     | N/A  | N/A   | N/A   | ✓     | ✓     | ✓     | ✓     | ✓
Touchscreen      | ✓¹   | ✓¹    | ✓     | ✓¹   | ✓¹    | -     | ✓     | ✓¹    | ✓¹    | ✓¹    | -
Pen              | ✓¹   | ✓¹    | ✓     | ✓¹   | ✓¹    | -     | ✓     | ✓¹    | ✓¹    | ✓¹    | -
WiFi             | ✓    | ✓     | ✓     | ✓    | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓
Bluetooth        | ✓    | ✓     | ✓     | ✓    | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓
Speakers         | ✓    | ✓     | ✓     | ✓    | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓
Buttons          | ✓    | ✓     | ✓     | ✓    | ✓     | ✓²    | ✓     | ✓     | ✓     | ✓     | ✓²
SD Card Reader   | ✓    | ✓     | ✓     | N/A  | N/A   | N/A   | ✓     | ✓     | ✓     | ✓     | ✓
Suspend          | ✓    | ✓     | ✓     | ✓    | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓
Hibernate        | ✓    | ✓     | ✓     | ✓    | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓
S0ix             | ?    | ✓¹    | ?     | ✓    | ✓     | ?     | ?     | ?     | ✓     | ✓     | ?
Sensors          | ✓    | ✓     | ✓     | ✓    | ✓     | ✓     | ✓     | ✓     | ✓     | ✓     | ✓
Battery Status   | ✓¹   | ✓¹    | ✓¹    | ✓¹   | ✓¹    | ✓¹    | ✓     | ✓¹    | ✓¹    | ✓¹    | ✓¹
Performance Modes| ?    | ✓¹    | ✓¹    | ✓¹   | ✓¹    | ?     | ✓¹    | ✓¹    | ✓¹    | ✓¹    | ✓¹
Dedicated GPU    | -    | ✓¹    | N/A   | N/A  | N/A   | N/A   | N/A   | N/A   | N/A   | N/A   | N/A
Cameras          | -    | -     | -     | -    | -     | ✓     | -     | -     | -     | -     | -

* ¹ Requires linux-surface kernel
* ² Requires linux 5.4+

<details>
<summary>Click to expand a table that uses colored emojis (may be better or worse depending on your emoji font)</summary>

* `✔️` - The feature is supported
* `?` - It is unknown whether the feature is supported. You are free to update it if you know
* `❌` - The feature is not supported and won't work
* `N/A` - The feature is not applicable to the device because it lacks the hardware for it.

**Hardware**     |**SB**|**SB2**|**SGO**|**SL**|**SL2**|**SL3**|**SP3**|**SP4**|**SP5**|**SP6**|**SP7**
:---------------:|:----:|:-----:|:-----:|:----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:
Keyboard         | ✔️    | ✔️     | ✔️     | ✔️    | ✔️¹    | ✔️¹    | ✔️     | ✔️     | ✔️     | ✔️     | ✔️
Touchpad         | ✔️    | ✔️     | ✔️     | ✔️    | ✔️¹    | ✔️¹    | ✔️     | ✔️     | ✔️     | ✔️     | ✔️
Tablet Mode      | ✔️    | ✔️     | ✔️     | N/A  | N/A   | N/A   | ✔️     | ✔️     | ✔️     | ✔️     | ✔️
Touchscreen      | ✔️¹   | ✔️¹    | ✔️     | ✔️¹   | ✔️¹    | ❌     | ✔️     | ✔️¹    | ✔️¹    | ✔️¹    | ❌
Pen              | ✔️¹   | ✔️¹    | ✔️     | ✔️¹   | ✔️¹    | ❌     | ✔️     | ✔️¹    | ✔️¹    | ✔️¹    | ❌
WiFi             | ✔️    | ✔️     | ✔️     | ✔️    | ✔️     | ✔️     | ✔️     | ✔️     | ✔️     | ✔️     | ✔️
Bluetooth        | ✔️    | ✔️     | ✔️     | ✔️    | ✔️     | ✔️     | ✔️     | ✔️     | ✔️     | ✔️     | ✔️
Speakers         | ✔️    | ✔️     | ✔️     | ✔️    | ✔️     | ✔️     | ✔️     | ✔️     | ✔️     | ✔️     | ✔️
Buttons          | ✔️    | ✔️     | ✔️     | ✔️    | ✔️     | ✔️²    | ✔️     | ✔️     | ✔️     | ✔️     | ✔️²
SD Card Reader   | ✔️    | ✔️     | ✔️     | N/A  | N/A   | N/A   | ✔️     | ✔️     | ✔️     | ✔️     | ✔️
Suspend          | ✔️    | ✔️     | ✔️     | ✔️    | ✔️     | ✔️     | ✔️     | ✔️     | ✔️     | ✔️     | ✔️
Hibernate        | ✔️    | ✔️     | ✔️     | ✔️    | ✔️     | ✔️     | ✔️     | ✔️     | ✔️     | ✔️     | ✔️
S0ix             | ?    | ✔️¹    | ?     | ✔️    | ✔️     | ?     | ?     | ?     | ✔️     | ✔️     | ?
Sensors          | ✔️    | ✔️     | ✔️     | ✔️    | ✔️     | ✔️     | ✔️     | ✔️     | ✔️     | ✔️     | ✔️
Battery Status   | ✔️¹   | ✔️¹    | ✔️¹    | ✔️¹   | ✔️¹    | ✔️¹    | ✔️     | ✔️¹    | ✔️¹    | ✔️¹    | ✔️¹
Performance Modes| ?    | ✔️¹    | ✔️¹    | ✔️¹   | ✔️¹    | ?     | ✔️¹    | ✔️¹    | ✔️¹    | ✔️¹    | ✔️¹
Dedicated GPU    | ❌    | ✔️¹    | N/A   | N/A  | N/A   | N/A   | N/A   | N/A   | N/A   | N/A   | N/A
Cameras          | ❌    | ❌     | ❌     | ❌    | ❌     | ✔️     | ❌     | ❌     | ❌     | ❌     | ❌
