## Machine Power State/Operation
### Overall
- ACPI S4 (platform ACPI hibernation or regular hibernation) does not work.
- S0ix, ACPI S4 (platform ACPI hibernation or regular hibernation), ACPI rebooting and regular rebooting, Suspending is not yet tested.
### Shutdown
  - Symptoms: similar to SP9, it is seeem to be powered off, but it is actually being on.
  - Workarounds: SP9's workaround should work, see in [here](https://github.com/linux-surface/linux-surface/wiki/Intel-12th-Generation-Devices-Issues#s5-acpi-shutdown-or-regular-shutdown-does-not-work)