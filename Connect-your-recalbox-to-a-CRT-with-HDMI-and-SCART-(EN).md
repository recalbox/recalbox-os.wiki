# Principle

# Cable wiring
As a first step you need to create the great cable to convert VGA to SCART see the post https://forum.recalbox.com/topic/3475/recalbox-sur-tv-crt-en-rgb/745

![](https://s3-eu-west-1.amazonaws.com/forums.recalbox.com/ac9ba3d3-29fc-4ff2-8644-aee71b62f043.png)

Second step you'll need a HDMI-VGA converter too and an 5-12V external power supply to activate the autoswitch to AV mode on the TV.

# Configuration

In the `config.txt` file, we set it up like we have a 1920x240 screen.
```
hdmi_cvt=1920 240 60 1 1 0 0
hdmi_disable_edid=0xa5000080 #Enables the ignoring of EDID/display data if your display doesn't have an accurate EDID.
 
hdmi_pixel_encoding=2 #Force the pixel encoding mode. By default it will use the mode requested from edid so shouldn't need changing. 
avoid_safe_mode=1
disable_overscan=0 #oversan enabled
hdmi_drive=2
hdmi_group=1
hdmi_mode=6
hdmi_force=1
```
in the `recalbox.conf` we force ES to be displayed in 480 interlaced, it stings a little bit the eyes, otherwise we use the CEA 8 HDMI for 240 non-interlaced, but you'll need a theme adapted to this low resolution.

```
system.es.videomode=CEA 6 HDMI
 
#global.videomode=CEA 4 HDMI
global.videomode=DMT 87 HDMI
```
then you have to tell libretro for each emulator to use part of the 1920x240 window, for that you have to create a config file for each emu: cf https://forum.recalbox.com/topic/18927/recalbox-6-1-on-screen-crt/9 to place in `/share/system/configs/retroarch`

For example my `megadrive.cfg` file
```
aspect_ratio_index = "23"
custom_viewport_width = "1792"
custom_viewport_height = "224"
custom_viewport_x = "104"
custom_viewport_y = "16"
```
the last 4 lines must be adapted according to the geometry of your screen. It is possible to find the values by adjusting from the retroarch menu.

# Useful links for retroarch core config

This link allows you to simply generate the configuration files for retroarch from a web interface

https://surchargeur-ra-rb.netlify.com/

next is coming soon :)