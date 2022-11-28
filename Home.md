Welcome to the linux-surface wiki!

[[Installation guide|Installation-and-Setup]] | [[Supported Devices and Features|Supported-Devices-and-Features]]

I have installed Ubuntu 22.10 on a Surface Studio 2 (32G, GTX1070). 

# Display
Initially I had the issue that only software rendering was working. Installing any Nvidia drivers (520, 515, 470) would result in a configuration where the screen would be split up: https://github.com/jakeday/linux-surface/issues/504 and another user mentioning it here: https://www.reddit.com/r/SurfaceLinux/comments/bp65gc/surface_studio_with_pop_osubuntu/ somehow using the 520 driver with a nomodeset on grub enabled the GPU for me.

# Sound
Currently I have no sound. Have tried all kind of options including retask tool. Up to now no sound is coming from the speakers. The soundbar is moving in the sound settings, but it does not come out of the speakers. A source I used trying to solve it: 

https://askubuntu.com/questions/1234745/realtek-alc269vb-not-playing-sound-on-ubuntu-server-18-04


# Camera
Both camera's (IR and normal) appear to be working, when testing initially the IR camera was selected first, but after "swapping" camera's in Cheese I could see the normal front-facing camera was working as well. 

# Touchscreen
Both the pen and the touchscreen appear to be operating. 