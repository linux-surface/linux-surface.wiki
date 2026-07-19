## Kernel Updates - A Word of Warning

Kernel updates have a history of breaking things on the Surface Pro 5.
What works today may not work tomorrow. Known victims:

### Camera (most fragile component)
- **Kernel 6.19**: Both cameras completely broken
  - dw9719 lost its i2c_device_id table (async notifier blocked)
  - int3472 avdd quirk disappeared (cameras get no power)
  - Fixed: https://github.com/EberhartLeberhart/surface-pro5-just-works
- **Kernel 6.18**: Cameras working, rear camera green image
- **Kernel 6.8**: Cameras working with manual pipeline setup

### v4l2loopback
- Breaks with almost every major kernel update
- API changes (v4l2_fh_add/del changed signature in 6.19)
- Always rebuild from source, never trust DKMS packages

### Graphics (i915)
- Occasional flickering regressions
- Usually sorts itself out after a minor update

### Power Button
- Key mapping has changed between versions
- Check your DE power settings after every major update

**Recommendation:** Before ANY kernel update, make a Timeshift 
snapshot. This is not optional advice.

If something breaks after an update - check the Camera Support 
wiki page and open issues first. Chances are someone has 
already encountered and fixed the same problem.