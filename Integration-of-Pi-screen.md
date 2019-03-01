For the Raspberry Pi touchscreen, I initially tried to use [this tutorial](http://www.circuitbasics.com/raspberry-pi-basics-setup-without-monitor-keyboard-headless-mode/), but even after lots of troubleshooting, ended up getting an error for which I could not find a fix. Since I could not get the headless Raspberry Pi to work, I switched gears and sourced the items I would need for a normal setup: an HDMI cable and a USB keyboard. The issue with my headless setup was with Putty, which I was trying to use to control the Pi, so once I had the correct materials, my Pi booted up without trouble. 

To get the touchscreen working, I used the instructions [here](http://www.spotpear.com/learn/EN/raspberry-pi/Raspberry-Pi-LCD/Drive-the-LCD.html) ("Use at yourself Raspbian OS/Retropie OS" section), which switches the Pi from an HDMI screen to the touchscreen. It worked briefly, but upon rebooting, only displayed a blank white screen. I spent some time trying to figure out if the Pi itself had stopped working (it hadn't), and with help eventually discovered that the Pi was fine and that I could change the config.txt file to switch it back to HDMI. After some comparison of normal config.txt files and the one I had with the touchscreen code, I determined which parts of the file would switch the Pi from HDMI to touchscreen. Using this code, I did manage to get the touchscreen working again, and switched between the two screens with little trouble. The config.txt that I used is copied below:

`# For more options and information see`

`# http://www.raspberrypi.org/documentation/configuration/config-txt.md`

`# Some settings may impact device functionality. See link above for details`


`# uncomment if you get no picture on HDMI for a default "safe" mode`

`#hdmi_safe=1`


`# uncomment this if your display has a black border of unused pixels visible`

`# and your display can output without overscan`

`#disable_overscan=1`


`# uncomment the following to adjust overscan. Use positive numbers if console`

`# goes off screen, and negative if there is too much border`

`#overscan_left=16`

`#overscan_right=16`

`#overscan_top=16`

`#overscan_bottom=16`


`# uncomment to force a console size. By default it will be display's size minus`

`# overscan.`

`#framebuffer_width=1280`

`#framebuffer_height=720`


`# uncomment if hdmi display is not detected and composite is being output`

`#hdmi_force_hotplug=1`


`# uncomment to force a specific HDMI mode (this will force VGA)`

`#hdmi_group=1`

`#hdmi_mode=1`


`# uncomment to force a HDMI mode rather than DVI. This can make audio work in`

`# DMT (computer monitor) modes`

`#hdmi_drive=2`

`# uncomment to increase signal to HDMI, if you have interference, blanking, or`

`# no display`

`#config_hdmi_boost=4`


`# uncomment for composite PAL`

`#sdtv_mode=2`


`#uncomment to overclock the arm. 700 MHz is the default.`

`#arm_freq=800`


`# Uncomment some or all of these to enable the optional hardware interfaces`

`#dtparam=i2c_arm=on`

`#dtparam=i2s=on`

`#dtparam=spi=on`

`#enable_uart=1`

`# Uncomment this to enable the lirc-rpi module`

`#dtoverlay=lirc-rpi`


`# Additional overlays and parameters are documented /boot/overlays/README`

`#LCD screen config.txt:`

`# Enable audio (loads snd_bcm2835)`

`#dtparam=audio=on`

`#dtoverlay=waveshare35a`

`#dtoverlay=ads7846,cs=1,penirq=17,penirq_pull=2,speed=1000000,keep_vref_on=1,swapxy=1,pmax=255,xohms=60,xmin=200,xmax=3900,ymin=200,ymax=3900`

`#hdmi_force_hotplug=1`

`#max_usb_current=1`

`#hdmi_group=2`

`#hdmi_mode=1`

`#hdmi_mode=87`

`#hdmi_cvt 480 320 60 6 0 0 0`

`#hdmi_drive=2`


`#Normal config.txt:`

`# Force the monitor to HDMI mode so that sound will be sent over HDMI cable`

`hdmi_drive=2`

`# Set monitor mode to DMT`

`hdmi_group=2`

`# Set monitor resolution to 1024x768 XGA 60Hz (HDMI_DMT_XGA_60)`

`hdmi_mode=16`

`# Make display smaller to stop text spilling off the screen`

`overscan_left=20`

`overscan_right=12`

`overscan_top=10`

`overscan_bottom=10`
