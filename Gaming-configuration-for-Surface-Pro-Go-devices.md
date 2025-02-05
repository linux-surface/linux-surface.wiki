# Important:
This section is not only for Surface Pro/Go devices, but for any low-end device where the aim is longer battery life.
This section will help in getting longer play time while keeping the device temperature low.

**It is important to note** that this will not magically make your device faster. It will reduce game impact on device performance, but this comes at a cost.


# Software needed:
- [MangoHud](https://github.com/flightlessmango/MangoHud)
- [GOverlay](https://github.com/benjamimgois/goverlay)
- [gamemode](https://github.com/FeralInteractive/gamemode)
- [powerdevil](https://github.com/KDE/powerdevil) or similar (optional, but recommended)


# Performance tweaks: 

## FPS reduction:

In the GOverlay Performance tab, change the VSYNC options to the following:

Vulkan: `ON`

OpenGL: `-N-`

In the FPS limiters:

Change the FPS limit to `Custom`, then enter the desired FPS.

Aim for a FPS value between 20 and 30 FPS, 30 being more responsive and smooth and 20 being good for battery life (at a cost of overall responsiveness and smoothness) with 24 being recommended. less than 20 is not recommended.

![image](https://github.com/linux-surface/linux-surface/assets/52582976/b92db966-7e63-4be8-97ed-76b2f797a6d5)

## GameMode tune:
Copy the following code to `~/.config/gamemode.ini`:
```
[general]
; The reaper thread will check every 5 seconds for exited clients, for config file changes, and for the CPU/iGPU power balance
reaper_freq=10

; The desired governor is used when entering GameMode instead of "performance"
desiredgov=powersave
; The default governor is used when leaving GameMode instead of restoring the original value
;defaultgov=powersave

; The iGPU desired governor is used when the integrated GPU is under heavy load
igpu_desiredgov=powersave
; Threshold to use to decide when the integrated GPU is under heavy load.
; This is a ratio of iGPU Watts / CPU Watts which is used to determine when the
; integraged GPU is under heavy enough load to justify switching to
; igpu_desiredgov.  Set this to -1 to disable all iGPU checking and always
; use desiredgov for games.
igpu_power_threshold=-1

; GameMode can change the scheduler policy to SCHED_ISO on kernels which support it (currently
; not supported by upstream kernels). Can be set to "auto", "on" or "off". "auto" will enable
; with 4 or more CPU cores. "on" will always enable. Defaults to "off".
softrealtime=off

; GameMode can renice game processes. You can put any value between 0 and 20 here, the value
; will be negated and applied as a nice value (0 means no change). Defaults to 0.
renice=0

; By default, GameMode adjusts the iopriority of clients to BE/0, you can put any value
; between 0 and 7 here (with 0 being highest priority), or one of the special values
; "off" (to disable) or "reset" (to restore Linux default behavior based on CPU priority),
; currently, only the best-effort class is supported thus you cannot set it here
ioprio=reset

; Sets whether gamemode will inhibit the screensaver when active
; Defaults to 1
inhibit_screensaver=1

[filter]
; If "whitelist" entry has a value(s)
; gamemode will reject anything not in the whitelist
;whitelist=RiseOfTheTombRaider

; Gamemode will always reject anything in the blacklist
;blacklist=HalfLife3
;    glxgears

[gpu]
; Here Be Dragons!
; Warning: Use these settings at your own risk
; Any damage to hardware incurred due to this feature is your responsibility and yours alone
; It is also highly recommended you try these settings out first manually to find the sweet spots

; Setting this to the keyphrase "accept-responsibility" will allow gamemode to apply GPU optimisations such as overclocks
;apply_gpu_optimisations=0

; The DRM device number on the system (usually 0), ie. the number in /sys/class/drm/card0/
;gpu_device=0

; Nvidia specific settings
; Requires the coolbits extension activated in nvidia-xconfig
; This corresponds to the desired GPUPowerMizerMode
; "Adaptive"=0 "Prefer Maximum Performance"=1 and "Auto"=2
; See NV_CTRL_GPU_POWER_MIZER_MODE and friends in https://github.com/NVIDIA/nvidia-settings/blob/master/src/libXNVCtrl/NVCtrl.h
;nv_powermizer_mode=1

; These will modify the core and mem clocks of the highest perf state in the Nvidia PowerMizer
; They are measured as Mhz offsets from the baseline, 0 will reset values to default, -1 or unset will not modify values
;nv_core_clock_mhz_offset=0
;nv_mem_clock_mhz_offset=0

; AMD specific settings
; Requires a relatively up to date AMDGPU kernel module
; See: https://dri.freedesktop.org/docs/drm/gpu/amdgpu.html#gpu-power-thermal-controls-and-monitoring
; It is also highly recommended you use lm-sensors (or other available tools) to verify card temperatures
; This corresponds to power_dpm_force_performance_level, "manual" is not supported for now
;amd_performance_level=high

[supervisor]
; This section controls the new gamemode functions gamemode_request_start_for and gamemode_request_end_for
; The whilelist and blacklist control which supervisor programs are allowed to make the above requests
;supervisor_whitelist=
;supervisor_blacklist=

; In case you want to allow a supervisor to take full control of gamemode, this option can be set
; This will only allow gamemode clients to be registered by using the above functions by a supervisor client
;require_supervisor=0

[custom]
; Custom scripts (executed using the shell) when gamemode starts and ends
;start=notify-send "GameMode started"
;    /home/me/bin/stop_ethmining.sh
start=sleep 10 && powerprofilesctl set power-saver
end=powerprofilesctl set balanced

;end=notify-send "GameMode ended"
;    /home/me/bin/start_ethmining.sh

; Timeout for scripts (seconds). Scripts will be killed if they do not complete within this time.
script_timeout=15
```
This is an optimized configuration with features disabled, in addition to power configuration control.

**Note:** Check that your DE supports `powerprofileselect` (like KDE Plasma and GNOME), if not:

If the DE has its own power manager or doesn't use any power management solution then you need to change the last few lines by deleting/editing the below:
`sleep 10 && powerprofilesctl set power-saver` and `powerprofilesctl set balanced`.

More information about PowerDevil and others power managers can be found [here](https://wiki.archlinux.org/title/Power_management):

# Surface Pen button remapping:
It is possible to remap the Surface Pen button to, for example, right click, thanks to [input_remapper](https://github.com/sezanzeb/input-remapper) .
for an up-to-date installation and usage guide, follow the instructions in the GitHub repo.

If you want to remap the button only for games, then create an empty preset (`empty`) and preset (`main`).
In Steam under under a game's launch options, add the following:

`input-remapper-control --command start /home/$USER/.config/input-remapper-2/presets/IPTS/main.json`

To auto load the `empty` preset with gamemode add:

`input-remapper-control --command start /home/$USER/.config/input-remapper-2/presets/IPTS/empty.json` to `end` section in config file to be `end= powerprofilesctl set balanced && input-remapper-control --command start /home/yassen/.config/input-remapper-2/presets/IPTS/empty.json`

## Tips and tricks:
* If the UI is laggy try debugging via typing `input-remapper-gtk -d` in the terminal.
* To map touch or the pen, select `IPTS device` NOT `IPTS xxxx:xxxx touchscreen`.
* When recording, an axis move might be recorded, after recording select the recorded file and open the advanced tab to remove axis move.
* If you want to repeat a mapping or have a stylus movement issue, disable `release input` in the advanced tab.

# Performance monitoring:
For performance monitoring, you can use MangoHud, which you can configure via GOverlay.

As of now, MangoHud cannot read the statistics and information of the Intel integrated GPU. As a workaround, you can use `sudo intel_gpu_top` in the terminal.

# Troubleshooting:
## Audio cracking:
This is due to low CPU clock combined with a relatively high load, to solve this, increase the latency using `PULSE_LATENCY_MSEC=75` where `75` is the latency amount (The value can be increased).