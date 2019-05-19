## SSH Commands
**Gain Root**  

    ssh root@[IP address of Recalbox]

**Mount Recalbox in Read/Write Mode**  

    mount -o remount,rw / 

**Stop EmulationStation**  

    /etc/init.d/S31emulationstation stop  

**Reboot Emulationstation**  

    /etc/init.d/S31emulationstation start 

**Change the Root password**

    passwd

**Shutdown Recalbox**

    poweroff

**Reboot Recalbox**

    reboot

**Take a Screenshot**

    raspi2png

It will take a screenshot and create a file under /share/system.

You can also add -f filename.png

**Network Information**

    ifconfig

**Check the CPU Temperature**

    cat /sys/class/thermal/thermal_zone0/temp  

Then divide the result by 1000 to get the temperature in Celcius.
***

## Files
RPi specific configuration, like, the overscan settings, overclocking, default video mode etc...

    nano /boot/config.txt  

**Recalbox Configuration File**

    nano /recalbox/share/system/recalbox.conf