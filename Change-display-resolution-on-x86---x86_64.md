Xrandr can be used to set the size, orientation or reflection of the outputs for a screen. A common use scenario would be to use a specific resolution less than the displays maximum resolution. For example a 1080p resolution on a 4K display, or a 720p resolution on a 1080p display. 



* ssh into your recalbox: [root terminal access](https://github.com/recalbox/recalbox-os/wiki/Root-access-on-terminal-%28EN%29)

Once connected perform the following:

`cp /etc/X11/xinit/xinitrc ~/.xinitrc`

This will copy ~/.xinitrc to /recalbox/share/system (/recalbox/share/system/.xinitrc). This will be the file that we will edit.

From here you can edit the file with vi/nano from ssh with your existing connection, or use winscp/filezilla to edit /recalbox/share/system/.xinitrc

* add this to /recalbox/share/system/.xinitrc (1080p as an example)

`xrandr -s 1920x1080`

* **Note** if you intend to use nano you may need to export the environment variable first with:

`export TERM=xterm`

`nano /recalbox/share/system/.xinitrc`



Here below is a working example .xinitrc that forces 720p resolution (Recalbox Build 18.04.20) :

    #!/bin/sh

    matchbox-window-manager -use_titlebar no -use_desktop_mode no -use_lowlight no &

    # set the keyboard
    systemsetting="python /usr/lib/python2.7/site-packages/configgen/settings/recalboxSettings.pyc"
    settings_lang="`$systemsetting -command load -key system.language`"

    # not always true (en_US for us), but it's really better than always english
    map_name=$(echo $settings_lang | cut -c 1-2)
    setxkbmap "${map_name}"

    # disable dpms to prevent screen to turns blank
    xset -dpms
    xset s off

    # to disable a video output (multi-screen setup) and prevent ES to be stretcht on all screens, 
    # uncomment the line below, and replace output_name by the output that you want disable on ES startup (ex: HDMI-0)
    # xrandr --output output_name --off

    ##### Force Display Output 1280x720
    xrandr -s 1280x720

    # auto hide cursor each 5 sec of inactivity
    hhpc -i 5 &

    #
    export HOME=/recalbox/share/system
    export LC_ALL="${settings_lang}.UTF-8"

    # without windowed, time must be sleeped to wait that matchbox ended to initialize :-(
    exec emulationstation --windowed

