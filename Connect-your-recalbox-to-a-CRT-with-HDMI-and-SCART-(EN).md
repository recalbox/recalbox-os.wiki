# Principle

# Cable wiring
to create the great cable to convert VGA to SCART see the post https://forum.recalbox.com/topic/3475/recalbox-sur-tv-crt-en-rgb/745

![](https://s3-eu-west-1.amazonaws.com/forums.recalbox.com/ac9ba3d3-29fc-4ff2-8644-aee71b62f043.png)

you'll need a HDMI-VGA converter too.

# Configuration

Dans le config.txt on configure comme si on avait un ecran 1920x240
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
dans le recalbox.conf on force ES à s'afficher en 480 entrelacé, ça pique un peut les yeux, sinon on utiliser les CEA 8 HDMI un 240 non entrelacé, mais il faudra un thème adapté à cette faible resolution
```
system.es.videomode=CEA 6 HDMI
 
#global.videomode=CEA 4 HDMI
global.videomode=DMT 87 HDMI
```
ensuite il faut dire à libretro pour chaque émulateur de n'utiliser d'une partie de la fenetre 1920x240, pour cela il faut créer un fichier de config pour chaque emu : cf https://forum.recalbox.com/topic/18927/recalbox-6-1-sur-écran-crt/9 à placer dans `/share/system/configs/retroarch`

Par exemple mon megadrive.cfg
```
aspect_ratio_index = "23"
custom_viewport_width = "1792"
custom_viewport_height = "224"
custom_viewport_x = "104"
custom_viewport_y = "16"
```
il faut adapter les 4 dernière ligne en fonction de la géométrie de l'ecran. Il est possible de trouver les valeurs en reglant depuis le menu de retroarch

next is coming soon :)