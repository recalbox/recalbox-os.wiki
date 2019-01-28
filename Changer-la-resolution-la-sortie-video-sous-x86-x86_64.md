Xrandr peut être utilisé pour définir la taille, l’orientation ou la réflexion des sorties d’un écran. Un scénario d'utilisation courante consisterait à utiliser une résolution spécifique inférieure à la résolution maximale de l'écran. Par exemple, une résolution de 1080p sur un écran 4K ou une résolution de 720p sur un écran 1080p.

* ssh dans votre recalbox: [root terminal access](https://github.com/recalbox/recalbox-os/wiki/Root-access-on-terminal-%28EN%29)

Une fois connecté, procédez comme suit:

`cp /etc/X11/xinit/xinitrc ~/.xinitrc`

Cela copiera ``~ / .xinitrc`` dans / recalbox / share / system (/recalbox/share/system/.xinitrc).

Ce sera le fichier que nous allons éditer.

À partir de là, vous pouvez éditer le fichier avec ``vi`` ou ``nano``en ssh avec votre connexion existante ou utiliser winscp / filezilla pour éditer 

`/recalbox/share/system/.xinitrc`.

# Connaître les sorties vidéo disponible:

dans votre terminal ssh taper a la suite.

`xrandr`

ce qui vous donne comme résultat les sortie vidéo disponible et leur résolutions 
exemple:

```Screen 0: minimum 320 x 200, current 1366 x 768, maximum 8192 x 8192
eDP-1 connected primary 1366x768+0+0 (normal left inverted right x axis y axis) 344mm x 193mm
   1366x768      60.06*+
   1360x768      59.80    59.96  
   1280x720      60.00    59.99    59.86    59.74  
   1024x768      60.04    60.00  
   960x720       60.00  
   928x696       60.05  
   896x672       60.01  
   1024x576      59.95    59.96    59.90    59.82  
   960x600       59.93    60.00   
VGA-1 disconnected (normal left inverted right x axis y axis)
HDMI-1 disconnected (normal left inverted right x axis y axis)
DP-1 disconnected (normal left inverted right x axis y axis)
```
  
# Changer la résolution:
 
  une fois votre résolution choisi ajoutez ceci à /recalbox/share/system/.xinitrc  

``xrandr --output eDP-1 --mode 1280x1024``

pour ce faire taper dans votre terminal ssh 

``nano /recalbox/share/system/.xinitrc``

Voici ci-dessous un exemple de .xinitrc qui force la résolution 1024p sur la sortie par default de ma machine.

```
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

xrandr --output eDP-1 --mode 1280x1024

# auto hide cursor each 5 sec of inactivity
hhpc -i 5 &

#
export HOME=/recalbox/share/system
export LC_ALL="${settings_lang}.UTF-8"

# without windowed, time must be sleeped to wait that matchbox ended to initialize :-(
exec emulationstation --windowed
```
# Changer de sortie vidéo: 

choisissez votre sortie parmi celles connu grace a la commande `xrandr` taper juste avant

 ```
eDP-1 connected primary 1366x768+0+0
VGA-1 disconnected (normal left inverted right x axis y axis)
HDMI-1 disconnected (normal left inverted right x axis y axis)
```
ajoutez la sortie voulut à /recalbox/share/system/.xinitrc

 (exemple avec la sortie hdmi) 

``xrandr --output HDMI-1 --mode 1920x1080``

 (exemple avec la sortie VGA) 

``xrandr --output VGA-1 --mode 1280x1024``

pour ce faire taper dans votre terminal ssh 

``nano /recalbox/share/system/.xinitrc``

Voici ci-dessous un exemple de .xinitrc qui force l'affichage sur la sortie HDMI de ma machine.

```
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

xrandr --output HDMI-1 --mode 1920x1080

# auto hide cursor each 5 sec of inactivity
hhpc -i 5 &

#
export HOME=/recalbox/share/system
export LC_ALL="${settings_lang}.UTF-8"

# without windowed, time must be sleeped to wait that matchbox ended to initialize :-(
exec emulationstation --windowed
```
# exemples de configuration

écran interne (eDP-1) désactiver et sortie externe (HDMI-1) activer:

`xrandr --output HDMI-1 --mode 1920x1080 --output eDP-1 --off`

écran interne (eDP-1) activer et sortie externe (HDMI-1) activer en mode écran duplique :

`xrandr --output eDP-1 --mode 1366x768 --scale 1x1 --output HDMI-1 --same-as eDP-1`

attention ces exemples ne fonctionnerons pas forcement bien sur votre écran pour cela `xrandr` possèdes une option ''--scale'' pour ajuster l'affichage sur les deux écrans

 Connaître la valeur a renseigner pour ``--scale``:

`eDP-1` 1366x768

`HDMI-1` 1920x1080

1920 ÷ 1366 = 1.4056

1080 ÷ 768 = 1,40625

`xrandr --output eDP-1 --mode 1366x768 --scale 1x1 --output HDMI-1 --same-as eDP-1 --scale 1.4056x1.4062`

# plus d'info 

https://doc.ubuntu-fr.org/xrandr

 