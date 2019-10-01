This integration method is temporary, waiting for the full support of the OGST case in Recalbox. A great thanks to  [littlebalup](https://forum.recalbox.com/uid/32680) for his work.


# What is OGST tft screen
[https://www.hardkernel.com/shop/ogst-gaming-console-kit-for-xu4/](https://www.hardkernel.com/shop/ogst-gaming-console-kit-for-xu4/)


# Installation

Prerequisite:
* An ODROID XU4(Q) with the OGST Gaming Concole kit.
* Recalbox installed (tested on the stable version 18.07.13, 2018 christmas beta, v6
0 and v6.1).
* Recalbox connected to internet.

The install script will:
* Download the package.
* Install the `/recalbox/share/system/custom.sh` script.
* Extract the logos pack to `/recalbox/share/system/tft_logos`.
* Replace the `/usr/bin/ffmpeg` binary with a new one. ( the existing one is too old and buggy for video loop operations...).
* Modify and re-compile `/usr/lib/python2.7/site-packages/configgen/emulatorlauncher.py`
* Reboot the system.

Installation procedure:
* Get [root access on terminal](https://github.com/recalbox/recalbox-os/wiki/Root-access-on-terminal-%28EN%29)
* Copy/paste to your terminal and execute the following command line for **Recalbox 2018**:
```
wget https://www.dropbox.com/s/jp85fh6j4lkoz8m/install.sh && chmod +x install.sh && ./install.sh
```

* Copy/paste to your terminal and execute the following command line for **Recalbox v6.0**:
```
wget https://www.dropbox.com/s/1c63n1kakkpylbw/install_6x.sh && chmod +x install_6x.sh && ./install_6x.sh
```

* Copy/paste to your terminal and execute the following command line for **Recalbox v6.1**:
```
curl -sL https://www.dropbox.com/s/9bhrq0bta8aah8o/install_6.1.sh | bash
```

That's it. Enjoy!


Notes:

After a Recalbox system update, you may have to do a re-installation. If you made some modifications (see the "Customization" section), make a backup of your `custom.sh` file and your 'tft_logos` folder before. Then restore them after installation.

The `custom.sh` script has been updated for the v6.1. If you made a personalized `custom.sh` script for an older version, you'll need to rebuild it based on the "official" new one, to use it on the v6.1.


# Some Information about how it works

* At system boot, the `/recalbox/share/system/custom.sh` script is ran (via the `/etc/init.d/S99custom` startup script) with the `start` argument to initialize the TFT screen and display the default logo.
* When a game (or Kodi) is started, the modified emulator launcher `/usr/lib/python2.7/site-packages/configgen/emulatorlauncher.pyc` run the `custom.sh` script with the launched emulator name as argument, displaying the coresponding logo to the TFT screen.
* The `custom.sh` script continues to run silently in backgroung the time the emulator is in process (the time python / emulatorlauncher process exists), waiting and watching the process stop.
* Once the emulator is stopped the `custom.sh` script display back the default logo.


# Customization

* All the logos (static images or videoclip) are stored in `/recalbox/share/system/tft_logos`.
* You can add, edit, remove, etc... the logos as you want but you may have to edit the `/recalbox/share/system/custom.sh` script accordingly for some changes to take effects (logo files path are stored in it as well as the loop parameter if you want to loop a videoclip). Take care to keep the script structure integrity.
* If you unfortunatly corrupted the `custom.sh` script, make a backup of your `tft_logos` folder if you made changes, re-do the installation procedure, then restore your 'tft_logos` folder if applicable.
* To be properly displayed, all the logos images or vidoeclips must be 320 x 240 pixels (the TFT screen resolution).
* Tested working *.mp4, *.jpg, *.png and *.gif files. All the files supported by ffmpeg should work. Try and see.


# Contributed work
## Some tests with specific RB intro videos
[Related thread on Recalbox forum (french)](https://forum.recalbox.com/topic/14391/ogst-odroid-n64-case)

[![OGST Tft Screen Support Recalbox ](http://img.youtube.com/vi/ZXZSbX--2xg/0.jpg)](http://www.youtube.com/watch?v=ZXZSbX--2xg)

https://youtu.be/ZXZSbX--2xg

## Some Videos in 320x240 format
Download this archive, and replace the default with the one you like :)
https://mega.nz/#!Kp8BkYoD!SAeq9xcDUX4po_Xmhed_KypmycQ8iQRS1SZI9vBRb3Q

## Completed video pack with all systems
From https://forum.recalbox.com/topic/14391/ogst-odroid-n64-case/97 thanx to @kevinnash
Completed video pack with all systems.
Download https://uptobox.com/gsic8c6h72fq