## Kernel Updates - A Word of Warning

Kernel updates have a history of breaking things on the Surface Pro 5.
What works today may not work tomorrow. Make a Timeshift snapshot before
any kernel update. This is not optional advice.

---

## The Camera Chain

Most camera problems on this device are easier to understand once you know
which layer you are looking at. The image passes through six of them:

OV8865 / OV5693 (sensor)
↓ MIPI CSI-2, raw Bayer
ipu3-cio2 (receiver) → /dev/video0..
↓
ImgU (hardware ISP) → debayer, white balance, NV12 out
↓
libcamera + IPA → tuning files, exposure/gain control
↓
PipeWire + camera portal → makes the camera available to applications
↓
Firefox / OBS / Snapshot ...


Two things are worth remembering:

- **The ImgU outputs NV12** — two planes, luminance and colour separately.
  Not every application handles that correctly.
- **Only one camera streams at a time.** The IPU3 has two CSI-2 receivers
  but a single ImgU. Switching cameras means stopping the other one.

---

## Known Problems by Layer

### Sensor and driver

* **Kernel 6.19: no cameras detected at all.** `dw9719` lost its
  `i2c_device_id` table between 6.18 and 6.19, so the VCM never binds and
  the async notifier stays blocked.
* **Only the full resolution works.** `ov8865` and `ov5693` write their mode
  registers only from the runtime-PM resume path. On IPU3 the sensor is held
  powered, so a format change never reaches the chip — you get one frame,
  then the pipeline stalls with a payload length mismatch. This is what the
  "green image" on 6.18 actually was.
* **The rear image is upside down.** The firmware reports a 180° rotation for
  both sensors, but measurement shows the rear needs a vertical flip only and
  the front none at all. Applying the reported rotation would break both.
* **No longer needed as of 6.19.8-surface-3:** the int3472 GPIO 151 quirk.
  The stock modules provide power correctly. If you still have a patched
  module from an earlier fix, it can be removed.

Fixes for the above: https://github.com/EberhartLeberhart/surface-kamera-treiber

### libcamera

* **Missing tuning files.** Without a sensor-specific `.yaml` the IPA falls
  back to `uncalibrated.yaml` — no colour correction, no white balance, no
  black level correction. A measured `ov8865.yaml` ships with the installer
  above. There is still none for the OV5693.
* **Not every advertised resolution works.** The IPU3 pipeline handler
  advertises sizes from a fixed list rather than validating them against the
  hardware. Some of them fail.

### Applications

* **OBS Studio: green image with bands.** The PipeWire camera source never
  assigns `linesize` for planes above the first, so NV12 arrives with a
  chroma stride of zero. Reported as
  [obsproject/obs-studio#13823](https://github.com/obsproject/obs-studio/issues/13823).
* **Firefox** needs `media.webrtc.camera.allow-pipewire` set to `true` in
  `about:config`, then a full restart.
* **Anything else that only handles single-planar formats** may show the same
  symptom. If an application renders these cameras green while Firefox and
  GNOME Snapshot are fine, suspect the application, not the driver. As a
  workaround, convert to a single-planar format and republish it:

gst-launch-1.0 pipewiresrc target-object=<node-id> !
video/x-raw,width=1280,height=720,framerate=30/1 !
videoconvert ! video/x-raw,format=YUY2 !
pipewiresink stream-properties="props,media.class=Video/Source,media.role=Camera,node.description=Camera (single-plane)"


---

## Other Components

**v4l2loopback** breaks with almost every major kernel update — the
`v4l2_fh_add/del` signature changed in 6.19. Always rebuild from source,
never trust DKMS packages.

**Graphics (i915)**: occasional flickering regressions, usually resolved by
the next minor update.

**Power button**: key mapping has changed between versions. Check your
desktop's power settings after every major update.

---

If something breaks after an update, check the Camera Support wiki page and
the open issues first. Chances are someone has already run into it.