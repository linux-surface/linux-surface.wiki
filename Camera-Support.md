Running the cameras on Surface is a work in progress.

This page will detail the steps required to be able to get the camera working on your device, with the current latest support.


# Kernel Support

On a Surface Go 2 a workaround is required to enable the front camera support:
### I2C Workaround

The kernel needs to have the following command line parameter added to the boot arguments. 

**acpi_enforce_resources=lax**

Where to put this is quite platform specific, however continuing the assumption that an Ubuntu or Debian based system is in use, we can infer that the system uses grub.

**On the Surface Go device itself,** edit the file "**/etc/default/grub"** and update the **GRUB_CMDLINE_LINUX_DEFAULT** entry to add the workaround:

```
 -GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
 +GRUB_CMDLINE_LINUX_DEFAULT="quiet splash acpi_enforce_resources=lax"
```

### IPU3 Firmware

The IPU3 used by the Surface requires some firmware to support the devices which is loaded at runtime. On Ubuntu/Debian based systems, this firmware is provided by the 'linux-firmware' package. 

The file:

**/lib/firmware/intel/ipu3-fw.bin**

is required to be present at kernel boot time to support loading of the IPU3 IMGU device.



# libcamera Support


# Testing


# Applications

## Chromium
