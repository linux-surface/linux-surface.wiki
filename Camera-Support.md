Running the cameras on Surface is a work in progress. 
Follow https://github.com/linux-surface/linux-surface/issues/91 for the ongoing discussions.


Please note that where your camera is marked as working (✅), the image quality is not expected to be perfect yet. The algorithms are still undergoing development, and need some camera specific tuning.

This page will detail the steps required to be able to get the camera working on your device, with the current latest support.

If you have successfully enabled your camera on a device not yet in this table, please update it:

| Device 	| Front 	| Back 	 	| IR 	 	|
|--------	|-------	|------	 	|----	 	|
| Surface Go	|  OV5693 ✅   	| OV8865 🚫   	|  OV7251 🚫 	|
| Surface Go 2	|  OV5693 ✅   	| OV8865 🚫   	|  OV7251 🚫 	|
| Surface Pro 4 |  OV5693 ✅   	| OV8865 ✅   	|  OV7251 🚫    |
| Surface Pro 5 |  OV5693 ✅   	| OV8865 🚫   	|  OV7251 🚫    |
| Surface Pro 6 |  OV5693 ✅   	| OV8865 ✅   	|  OV7251 🚫    |
| Surface Pro 7 |  OV5693 🚫   	| OV8865 🚫   	|  OV7251 🚫    |
| Surface Book 1|  OV5693 ✅   	| OV8865 ✅   	|  OV7251 🚫    |
| Surface Book 2 13"|  OV5693 ✅   	| OV8865 ✅   	|  OV7251 🚫    |
| Surface Laptop 3 15" AMD|  OV5693 ✅   	| Null  	|  OV7251 ✅    |

**The Surface Pro 7 and the Surface Book 3 uses an IPU4 which can not be supported at this time**

# Kernel Support

Kernel patches and drivers are required to be built to support your device.
The best way to obtain these for a Surface device is to use one of the binary releases provided by this repository.
Alternatively, you can also build a kernel yourself and apply the `cameras.patch` found in this repository under `patches/<version>/cameras.patch` (e.g. `patches/v5.12/cameras.patch`).

Supporting the Camera on the Surface range requires extending the Intel IPU3 driver to support the Windows based ACPI definitions. This is being handled by an extension to the IPU3-CIO2 driver called the CIO2-Bridge.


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

To test the cameras on the Surface devices we need [libcamera](https://libcamera.org) to provide the userspace support required to operate the cameras.

### Build libcamera from the latest git source

*On Arch Linux, you can simply install [libcamera-clang-git](https://aur.archlinux.org/packages/libcamera-clang-git/) from AUR instead of the following steps. See the comments for troubleshooting.*

Note the use of 'clang' to compile. This is optional, however required if you wish to build libcamera with Chromium.

First install the required dependencies (e.g. on Debian/Ubuntu, **a '\\' denotes the line is continued**)

```
$ sudo apt install \
    build-essential meson ninja-build pkg-config libgnutls28-dev openssl \
    python3-pip python3-yaml python3-ply python3-jinja2 \
    qtbase5-dev libqt5core5a libqt5gui5 libqt5widgets5 qttools5-dev-tools \
    libtiff-dev libevent-dev \
    gstreamer1.0-tools libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev \
    clang libc++-dev libc++abi-dev
```

If you want to be able to test with QCam, you'll need the QT5 library dependencies:
```
$ sudo apt install \
    qtbase5-dev libqt5core5a libqt5gui5 libqt5widgets5 qttools5-dev-tools libtiff-dev
```

And now obtain and build libcamera:
```
$ git clone https://git.libcamera.org/libcamera/libcamera.git
$ cd libcamera
```

Configure libcamera minimally for the Surface
```
$ CC=clang CXX=clang++ meson build -Dpipelines=uvcvideo,ipu3 -Dprefix=/usr -Dgstreamer=enabled
$ ninja -C build
$ sudo ninja -C build install
```

#### Troubleshooting

Running on a fresh system, I needed to run this, and it doesn't hurt to be sure (*but shouldn't be needed*):

`$ ldconfig`

If your distro doesn't provide meson>=0.55, you can use the following methods to install the latest meson for building:

##### From PyPI

```
$ sudo pip3 install -U meson
```

Usually you shouldn't use `sudo pip` because it might conflict with your distro's package manager. However, it is a [documented method](https://mesonbuild.com/Getting-meson.html#installing-meson-with-pip) to install meson. And if you have different versions installed for user and system-wide, or only install meson for user, `sudo ninja -C build install` might not work.

##### From MPR

[MPR](https://mpr.hunterwittenborn.com/) is like AUR for Debian/Ubuntu. To use it, you need to install [makedeb](https://docs.hunterwittenborn.com/makedeb/).

After installing makedeb, pull meson's PKGBUILD from MBR:
```
$ git clone https://mpr.hunterwittenborn.com/meson.git
$ cd meson
$ cat PKGBUILD  # Have a look at the PKGBUILD
```

If your apt version is lower than 1.9, makedeb cannot install the dependencies for you, and you'll need to install the packages in `makedepends` array manually. Then build and install the package:

```
$ makedeb -si
```

Alternatively, use the method above to install MPR helper [tap](https://mpr.hunterwittenborn.com/packages/tap/), and install meson through tap:
```
$ tap install meson
```

### Ensure your user account has permissions

Make sure your user is part of the 'video' group. (you only need to do this once on the machine)
```
$ sudo usermod -aG video $USER
$ newgrp video
```

### Test with 'cam'

Now you can run cam --list and you should see the sensor listed
```
$ cam --list
Available cameras:
1: Internal front camera (\*SB*.PCI0.LNK1)
```

and running qcam should (all being well) get you a view of the video capture.

`$ qcam`


# Applications

## Cheese

Cheese uses Gstreamer to read from cameras, but we have reports that it currently fails due to trying to instantiate two IPA managers. ~~This is a bug in libcamera, and is under investigation. It is not expected to work until this bug is resolved.~~ *The latest libcamera has fixed this issue.*

## Chromium

Chromium integration is being developed, and a development tree is available at: https://github.com/libcamera-org/chromium/
This is not yet available in a packaged form, and requires building Chromium from source. This is no small undertaking, community support in packaging this for a binary release is welcome.


Building chromium is documented at https://chromium.googlesource.com/chromium/src/+/master/docs/linux/build_instructions.md

The steps are replicated here to demonstrate all commands required to build on a clean ubuntu-20.04 based build system, specifically building the required branch for libcamera integration.

**This will require approximately 50 GB of free disk space, and may be expected to take between 4-8 hours or more to complete depending on your system.**

Obtain the sources:

```
$ git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
$ export PATH="$PATH:${HOME}/depot_tools"

$ mkdir ~/chromium && cd ~/chromium
$ fetch --nohooks chromium
$ cd src
```

Make sure we have all dependencies:

```
$ sudo apt upgrade -y
$ sudo apt install gnome-keyring libva-dev libdri2-dev mesa-common-dev \
      python python2.7 libx11-xcb-dev
$ sudo ./build/install-build-deps.sh --unsupported
$ gclient runhooks
```

Use the custom Surface Chromium Branch:

```
$ git remote add github https://github.com/libcamera-org/chromium.git
$ git fetch github
$ git checkout -b surface github/surface

$ gclient sync -D
```

Build:

```
$ gn gen out/Default \
	--args="is_debug=false is_component_build=true symbol_level=0 \
		enable_nacl=false blink_symbol_level=0 use_gold=false \
		use_sysroot=false is_clang=true clang_use_chrome_plugins=false \
		use_lld=false is_clang=true use_custom_libcxx=true \
		libcxx_abi_unstable=false use_gnome_keyring=false \
		use_libcamera=true"

$ autoninja -C out/Default chrome
```

And then we can run and test:

`$ out/Default/chrome`

## GStreamer Loopback Device for other Applications

Right now only applications using libcamera (directly or indirectly, e.g. via the gstreamer plugin) are supported.
It is, however, possible to use gstreamer to create a loopback device.
To do this, you have to install `v4l2loopback-dkms` and run
```
sudo modprobe v4l2loopback video_nr=42 card_label="virtualcam" exclusive_caps=1
```
to set up the kernel module and
```
gst-launch-1.0 libcamerasrc camera-name='\\_SB_.PCI0.I2C2.CAMF' ! \
    video/x-raw,width=1280,height=720,framerate=30/1,format=NV12 \
    ! videoconvert ! video/x-raw,format=YUY2 ! queue ! \
    v4l2sink device=/dev/video42
```
to create the loopback device.
Note that you may need to change `camera-name`, `v4l2sink device`, and/or other parameters for your setup.


If you have only one camera, it may be simpler to call:
```
gst-launch-1.0 libcamerasrc ! \
    video/x-raw,width=1280,height=720,framerate=30/1,format=NV12 \
    ! videoconvert ! video/x-raw,format=YUY2 ! queue ! \
    v4l2sink device=/dev/video42
```


# Development Information

## Module IDs and Sensor Mappings

| Device  | ISP   | Front Sensor | Front Module | Rear Sensor | Rear Module | IR Sensor | IR Module |
|---------|-------|--------------|--------------|-------------|-------------|-----------|-----------|
| SGo1    | IPU3  | OV5693       | YHCU         | OV8865      | YHCT        | OV7251    | YHCV      |
| SGo2    | IPU3  | OV5693       | YHCU         | OV8865      | YHCT        | OV7251    | YHCV      |
| SB1     | IPU3  | OV5693       | MSHW0070     | OV8865      | MSHW0071    | OV7251    | MSHW0072  |
| SB2 13" | IPU3  | OV5693       | MSHW0140     | OV8865      | MSHW0141    | OV7251    | MSHW0142  |
| SB2 15" | IPU3  | OV5693       | MSHW0150     | OV8865      | MSHW0151    | OV7251    | MSHW0152  |
| SB3 13" | IPU4  | OV5693       | MSHW0210     | OV8865      | MSHW0211    | OV7251    | MSHW0212  |
| SB3 15" | IPU4  | OV5693       | MSHW0200     | OV8865      | MSHW0201    | OV7251    | MSHW0202  |
| SL1     | IPU3  | OV9734       | MSHW0073     | -           | -           | OV7251    | MSHW0074  |
| SL2     | IPU3  | OV9734       | MSHW0073     | -           | -           | OV7251    | MSHW0074  |
| SP4     | IPU3  | OV5693       | MSHW0070     | OV8865      | MSHW0071    | OV7251    | MSHW0072  |
| SP5     | IPU3  | OV5693       | MSHW0120     | OV8865      | MSHW0121    | OV7251    | MSHW0122  |
| SP6     | IPU3  | OV5693       | MSHW0120     | OV8865      | MSHW0121    | OV7251    | MSHW0122  |
| SP7     | IPU4  | OV5693       | MSHW0190     | OV8865      | MSHW0191    | OV7251    | MSHW0192  |

Note: SL3 and SLGo1 use generic USB cameras and work out of the box.


## ACPI Sensor IDs

| Sensor ID | ACPI ID          |
|-----------|------------------|
| AR0330    | APTA0330         |
| IMX135    | INT3471          |
| OV2680    | OVTI2680         |
| OV2740    | INT3474          |
| OV5648    | OVTI5648         |
| OV5693    | INT33BE          |
| OV7251    | INT347E          |
| OV8835    | OV8835, OVTI8835 |
| OV8865    | INT347A          |
| OV9734    | OVTI9734         |