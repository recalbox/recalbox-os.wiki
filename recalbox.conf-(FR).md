## Introduction 

Recalbox possède un outil de configuration avancée nommé `recalbox.conf`qui vous permet de modifier des options qui ne sont pas disponibles dans emulationstation.

Pour l'éditer vous pouvez utiliser soit : 
- le moyen le plus simple est d'utiliser [le web manager](https://www.youtube.com/watch?v=pxq_8RXSRjg). Ce dernier est accessible via :  

    Windows: `http://recalbox/` ou saisissez votre adresse IP.   
    Linux/Mac: `http://recalbox.local/` ou saisissez votre adresse IP.
   
Dans le menu du gauche, allez maintenant dans `recalbox.conf`   
- Les dossiers de recalbox partagés sur le réseau local. Le fichier **`recalbox.conf`** est disponible dans le répertoire nommé **`system`**.
- Un [[accès root|accès-root-sur-Terminal--(FR)]] et éditer le fichier présent dans le système à l'emplacement `/recalbox/share/system/recalbox.conf`.

**Pour les utilisateurs de Windows** : Si vous n'utilisez pas l'option via le webmanager, vous devez utiliser un vrai éditeur de texte, comme **NotePad++**. L'éditeur de texte présent par défaut dans Windows insert de mauvais caractères dans le fichier, le rendant illisible par le système.

Le `;` au début d'une ligne, signifie que celle-ci est désactivée. Retirez le `;` pour activer l'option associée à la ligne.

## I - Options disponibles

- **A - Options Système**
  - définir la gestion d'alimentation
  - définir le temps des vidéos de démarrage
  - activer / désactiver fbcp (framebuffer utilisé pour les écrans gpio/spi)
  - activer / désactiver le démarrage automatique de recalbox-manager
  - définir la version du recalbox-manager utilisée
  - activer / désactiver l'option sécurité
  - définir le mode vidéo de emulationstation
  - définir le style de menu pour emulationstation
  - définir les options de démarrage / affichage de emulationstation
  - définir la gestion des raccourcis spéciaux en jeu
  - cacher kodi dans emulationstation
  - lancer kodi au démarrage du système
  - définir le mode vidéo de kodi
  - attribuer le bouton X au démarrage de kodi
  - définir le délai réseau de kodi
- **B - Réseau**
  - définir le "hostname"
  - saisir la clé et SSID du wifi
  - définir jusqu'à 3 réseaux wifi (le system se connectera au premier qui sera disponible)
  - activer / désactiver le samba
  - activer / désactiver virtual-gamepads
  - activer / désactiver ssh
- **C - Audio**
  - définir la sortie audio
  - définir le volume audio
  - activer / désactiver les musiques en arrière plan de es
- **D - Manettes**
  - activer / désactiver les contrôleurs bluetooth
  - sélectionner le pilote PS3 
  - activer / désactiver les contrôleurs sur gpio
  - activer / désactiver les contrôleurs via le pilote DB9 de marqs
  - activer / désactiver les contrôleurs via le pilote gamecon de marqs
  - activer / désactiver les contrôleurs xarcade
- **F - Langue et clavier**
  - définir la langue
  - définir l'agencement du clavier
  - définir le fuseau horaire
- **G - Mises à jour**
  - activer / désactiver de contrôle de présence des mises à jour
  - définir le type de mises à jour
- **H - Configuration globale émulateurs - détaillée ci-dessous**
- **I - Configuration des émulateurs par core**   
- **J - Configuration Netplay**
  - activer / désactiver le netplay
  - définir le surnom afficher dans le lobby Netplay
  - définir le port réseau
  - activer / désactiver le MITM
## II - Configuration des émulateurs
### 1 - Configuration globale

**Variables disponibles :**
* **videomode** : défini le mode vidéo (utilisez tvservice pour obtenir les valeurs compatibles). Utilisez _default_ pour désactiver le switch videomode (pour les écrans crt)   
exemple : `global.videomode=CEA 4 HDMI`  
* **shaderset** : défini le set de shaders pour tous les émulateurs (none, retro, scanlines) voir [[shaders configuration|Shaders-configuration-(FR)]]  
exemple : `global.shaderset=retro`  
* **integerscale** : active / desactive l'option integerscale "pixel perfect" dans les jeux     
exemple : `global.integerscale=0`  
* **shaders** : défini le chemin vers le "shader" ou le "shader preset" (glsl ou glslp)  
exemple : `global.shaders=/recalbox/share_init/shaders/scanline.glslp`  
* **ratio** : défini le ratio utilisé pour les jeux (_16/9_, _4/3_, _16/10_, _auto_ ou _custom_)  
exemple : `global.ratio=16/9`  
* **smooth** : lissage des jeux  
exemple : `global.smooth=0`  
* **rewind** : active / désactive le rembobinage en jeu (peut ralentir l'émulation)  
exemple : `global.rewind=1`  
* **autosave** : active / désactive l'option permettant de sauvegarder / charger automatiquement lors du lancement / fermeture d'un jeu  
exemple : `global.autosave=0`  
* **retroachievements** : active / désactive les retroachievements en jeu  
exemple : `global.retroachievements=0`  
* **retroachievements hardcore mode** : active / désactive le mode hardcore de retroachievements en jeu (désactivation du rembobinage et des savestates)      
exemple : `global.retroachievements.hardcore=0`  
* **retroachievements username** : défini votre nom d'utilisateur retroachievements  
exemple : `global.retroachievements.username=`  
* **retroachievements password** : défini votre mot de passe retroachievements  
exemple : `global.retroachievements.password=`  
* **inputdriver** : force le pilote "input" utilisé dans retroarch (auto, sdl2, udev)  
exemple : `global.inputdriver=auto`

La configuration par défaut : 
```
global.videomode=CEA 4 HDMI
global.shaderset=none
global.integerscale=0
global.shaders=
global.ratio=auto
global.smooth=1
global.rewind=1
global.autosave=0
global.retroachievements=0
global.retroachievements.hardcore=0
global.retroachievements.username=
global.retroachievements.password=
global.inputdriver=auto
```
Si vous souhaitez activer le lissage des jeux pour tous les émulateurs, définissez `global.smooth=1`.  
Si vous souhaitez ajouter des scanlines pour tous les émulateurs, définissez `global.shaders=/recalbox/share_init/shaders/scanline.glslp`.


### 2 - Configuration spécifique pour chaque émulateur
Chaque émulateur peut être configuré de manière indépendante. Utilisez le nom du système et définissez les variables.

**Systèmes disponibles :**

 _, 3do_
 _, amstradcpc_
 _, apple2_
 _, atari2600_
 _, atari5200_
 _, atari7800_
 _, atarist_
 _, c64_
 _, cavestory_
 _, channelf_
 _, colecovision_
 _, dreamcast_
 _, dos_
 _, fba_
 _, fba_libretro_
 _, fds_
 _, gamegear_
 _, gba_
 _, gb_
 _, gbc_
 _, gw_
 _, jaguar_
 _, lutro_
 _, lynx_
 _, mame_
 _, mastersystem_
 _, megadrive_
 _, moonlight_
 _, msx_
 _, msx1_
 _, msx2_
 _, n64_
 _, nds_
 _, nes_
 _, neogeo_
 _, neogeocd_
 _, ngp_
 _, ngpc_
 _, o2em_
 _, pcengine_
 _, pcenginecd_
 _, prboom_
 _, psx_
 _, satellaview_
 _, scummvm_
 _, sega32x_
 _, segacd_
 _, sg1000_
 _, snes_
 _, supergrafx_
 _, vectrex_
 _, virtualboy_
 _, wswan_
 _, wswanc_
 _, zx81_
 _, zxspectrum_
 _, x68000_

**Liste des cores libretro de chaque système :**  
 
 * **3d0 panasonic :** 4d0 
 * **amstradcpc :** cap32 
 * **atari800 :** atari800
 * **atari2600 :** stella  
 * **atari5200 :** atari800
 * **atari7800 :** prosystem   
 * **atarist :** hatari
 * **c64 :** vice 
 * **cavestory :** nxengine
 * **colecovision :** bluemsx  
 * **fairchild :** freechaf 
 * **fba_libretro :** fba_alpha
 * **gb / gbc :** gambatte - tgbdual -mgba
 * **gba :** gpsp - mgba - meteor 
 * **gw :** gw 
 * **intellivision :** freeintv
 * **jaguar:** virtualjaguar   
 * **lynx :** handy - mednafen_lynx  
 * **lutro :** lutro 
 * **msx / msx1 / msx2:** bluemsx - fmsx  
 * **mame :** imame4all - mame2003 - mame2010 - mame2003-plus
 * **megadrive / mastersystem / gamegear / sega32x / segacd / sg1000 :** genesisplusgx - picodrive 
 * **n64 :** mupen64plus  - glupen64 
 * **nds :** desmume - melonds
 * **neogeo :** imame4all - mame2003 - mame2010 - fba_alpha
 * **neogeocd:** fba_alpha     
 * **nes / fds :** fceumm - fceunext - nestopia 
 * **ngp / ngpc :** mednafen_ngp 
 * **o2em :** o2em 
 * **pc98 :**  np2kai 
 * **pcengine / pcenginecd /supergrafx :** mednafen_supergrafx - pce
 * **pokémon mini :**  pokemini
 * **prboom :** prboom  
 * **psx :** pcsx_rearmed - mednafen_psx - mednafen_psx_hw
 * **scummvm :** scummvm 
 * **sharp x68000 :** px68k 
 * **sinclair zx spectrum /sinclair zx81:** fuse    
 * **snes / satellaview /sufami turbo :** snes9x2005 - snes9x2010 - snes9x
 * **thomson  :** theodore
 * **videopack :** o2em  
 * **virtualboy :** vb  
 * **vectrex :** vecx  
 * **wswan / wswanc :** mednafen_wswan  
 * **zx81 :** zx81  
 * **zxspectrum :** fuse  

**Variables disponibles :**
* **videomode** : défini le mode vidéo (utilisez tvservice pour obtenir les valeurs compatibles).  
exemple : `snes.videomode=CEA 4 HDMI`  
* **integerscale** : active / désactive integerscale "pixel perfect" in games  
exemple : `snes.integerscale=0  
* **shaders** : défini le chemin vers le "shader" ou le "shader preset" (glsl ou glslp)  
exemple : `snes.shaders=/recalbox/share_init/shaders/scanline.glslp`  
* **ratio** : défini le ratio utilisé pour les jeux (_16/9_, _4/3_, _16/10_, _auto_ ou _custom_)  
exemple : `snes.ratio=4/3`  
* **smooth** : lissage des jeux  
exemple : `snes.smooth=0`  
* **rewind** : active / désactive le rembobinage en jeu (peut ralentir l'émulation)  
exemple : `snes.rewind=1`  
* **autosave** : active / désactive autosave/load in games during game's exit/start  
exemple : `global.autosave=0`  
* **core** : défini le core utilisé pour l'émulation (les cores libretro sont localisés dans /usr/lib/libretro)  
exemple : `snes.core=snes9x_next`  
* **emulator** : défini l'émulateur utilisé pour l'émulation (les émulateurs sont : retorarch, fba2x, mupen64)  
exemple : `neogeo.emulator=fba2x`  
* **configfile** : force le chargement de votre propre fichier de configuration. Recalbox n'automatisera pas la configuration de l'émulateur.  
exemple : `snes.configfile=/path/to/my/configfile.cfg`  



## III - Le fichier recalbox.conf par défaut pour rpi3  
```
# System Variable
# You can configure your recalbox from here
# To set a variable, remove the first ; on the line



# ------------ A - System Options ----------- #
#    Uncomment the system.power.switch you use
;system.power.switch=ATX_RASPI_R2_6      # http://lowpowerlab.com/atxraspi/#installation
;system.power.switch=MAUSBERRY           # http://mausberry-circuits.myshopify.com/pages/setup
;system.power.switch=REMOTEPIBOARD_2003  # http://www.msldigital.com/pages/support-for-remotepi-board-2013
;system.power.switch=REMOTEPIBOARD_2005  # http://www.msldigital.com/pages/support-for-remotepi-board-plus-2015
;system.power.switch=WITTYPI             # http://www.uugear.com/witty-pi-realtime-clock-power-management-for-raspberry-pi
;system.power.switch=PIN56ONOFF          # https://github.com/recalbox/recalbox-os/wiki/Add-a-start-stop-button-to-your-recalbox-(EN)
;system.power.switch=PIN56PUSH           # https://github.com/recalbox/recalbox-os/wiki/Add-a-start-stop-button-to-your-recalbox-(EN)
;system.power.switch=PIN356ONOFFRESET    # https://github.com/recalbox/recalbox-os/wiki/Add-a-start-stop-button-to-your-recalbox-(EN)
;system.power.switch=PIN356PUSHRESET     # https://github.com/recalbox/recalbox-os/wiki/Add-a-start-stop-button-to-your-recalbox-(EN)

## fbcp FrameBuffer Copy Program
## For small TFT screen on GPIO and SPI
## See https://github.com/recalbox/recalbox-os/wiki/Utility---Use-of-fbcp-for-small-TFT-screen-%28EN%29 for details
## Needed for Waveshare 3.2" 3.5" TFT screen, 2.8" Adafruit screen
## See https://github.com/recalbox/recalbox-os/wiki/TFT-Screen-SPI-Bus-%28EN%29
## for support and configuration details needed by /boot/config.txt
system.fbcp.enabled=0

## Splash screen duration
## 0: Video will be played for 20 seconds (default)
## -1: All the video will be played (it won't be stopped automatically)
## >0 : Time before the video will be stopped (in seconds)
system.splash.length=0

## Recalbox Manager (http manager)
system.manager.enabled=1
## 1 or 2, depending on the manager version you wish
system.manager.version=2

## Recalbox security
# enforce security
# samba password required
# disable virtual gamepads
system.security.enabled=0

## Recalbox API (REST)
system.api.enabled=0

## Allow a specific resolution for ES only from the command : tvservice -m [MODE]
## Leave commented for the default usual behaviour
;system.es.videomode=CEA 4 HDMI

## EmulationStation
### menu style
### default -> default all options menu
### none -> no menu except the game search menu
### bartop -> less menu, only needed for bartops
emulationstation.menu=default
### Select a system to show on boot (use rom directory name) (string)
emulationstation.selectedsystem=favorites
### Show the gamelist of the first or selected system on boot (0,1)
emulationstation.bootongamelist=0
### Disable system view. ES will boot and show ONLY the first or selected system (0,1)
emulationstation.hidesystemview=0
### Parse Gamelists only. Show only games listed in gamelist.xml files (0,1)
emulationstation.gamelistonly=0
### Force basicgameList view to be displayed, even if your game systems are scraped (0,1)
emulationstation.forcebasicgamelistview=0

## Emulator special keys
## default -> default all special keys
## nomenu -> cannot popup the emulator menu
## none -> no special keys in emulators
system.emulators.specialkeys=default

## Show or hide kodi in emulationstation (0,1)
kodi.enabled=1
## Start kodi at launch (0,1)
kodi.atstartup=0
## set x button shortcut (0,1)
kodi.xbutton=1

## Allow a specific resolution for Kodi only from the command : tvservice -m [MODE]
## By default is using the default resolution of your screen
kodi.videomode=default

## Kodi can wait for a network component before starting
## waithost is the ip or hostname that must answer to a ping to validate the availability
## waittime is the maximum time waited when kodi boots
## if waitmode is required, kodi will not start if the component is not available
## if waitmode is wish, kodi will start if the component is not available
## if waitmode is not set or has another value, kodi will start immediately
;kodi.network.waitmode=required
;kodi.network.waittime=10
;kodi.network.waithost=192.168.0.50

## Hyperion
## Hyperion allows you to use an ambilight like led system on your recalbox
## Use hypercon to create your configuration file, and copy it in /recalbox/share/system/configs/hyperion/hyperion.config.json
hyperion.enabled=0


# ------------ B - Network ------------ #
## Set system hostname
system.hostname=RECALBOX
## Activate wifi (0,1)
wifi.enabled=0
## Set wifi region
## More info here: https://github.com/recalbox/recalbox-os/wiki/Wifi-country-code
wifi.region=US
## Wifi SSID (string)
;wifi.ssid=new ssid
## Wifi KEY (string)
## after rebooting the recalbox, the "new key" is replace by a hidden value "enc:xxxxx"
## you can edit the "enc:xxxxx" value to replace by a clear value, it will be updated again at the following reboot
## Escape your special chars (# ; $) with a backslash : $ => \$
;wifi.key=new key

## Wifi - static IP
## if you want a static IP address, you must set all 3 values (ip, gateway, and netmask)
## if any value is missing or all lines are commented out, it will fall back to the
## default of DHCP
;wifi.ip=manual ip address
;wifi.gateway=new gateway
;wifi.netmask=new netmask

# secondary wifi (not configurable via the user interface)
;wifi2.ssid=new ssid
;wifi2.key=new key
# defaults to dhcp. uncomment for static ip
;wifi2.ip=manual ip address
;wifi2.gateway=new gateway
;wifi2.netmask=new netmask

# third wifi (not configurable via the user interface)
;wifi3.ssid=new ssid
;wifi3.key=new key
# defaults to dhcp. uncomment for static ip
;wifi3.ip=manual ip address
;wifi3.gateway=new gateway
;wifi3.netmask=new netmask

## Samba share
system.samba.enabled=1
### Virtual Gamepads
system.virtual-gamepads.enabled=1
### SSH
system.ssh.enabled=1

# ------------ C - Audio ------------ #
## Set the audio device (auto, hdmi, jack)
audio.device=auto
## Set system volume (0..100)
audio.volume=90
## Enable or disable system sounds in ES (0,1)
audio.bgmusic=1



# -------------- D - Controllers ----------------- #
# Enable support for standard bluetooth controllers
controllers.bluetooth.enabled=1


## Please enable only one of these
# -------------- D1 - PS3 Controllers ------------ #
##Enable PS3 controllers support
controllers.ps3.enabled=1
## Choose a driver between bluez, official and shanwan
## bluez -> bluez 5 + kernel drivers, support official and shanwan sisaxis
## official -> sixad drivers, support official and gasia sisaxis
## shanwan -> shanwan drivers, support official and shanwan sisaxis
controllers.ps3.driver=bluez


# ------------ D2 - GPIO Controllers ------------ #
## GPIO Controllers
## enable controllers on GPIO with mk_arcarde_joystick_rpi (0,1)
controllers.gpio.enabled=0
## mk_gpio arguments, map=1 for one controller, map=1,2 for 2 (map=1,map=1,2)
controllers.gpio.args=map=1,2
## Custom mk_gpio arguments,
## map=5 gpio1=Y-,Y+,X-,X+,start,select,a,b,tr,y,x,tl,hk  for one controller,
## map=5 gpio1=pin1,pin2,pin3,.....,pin12,pin13
## map=5,6 gpio1=Y-,Y+,X-,X+,start,select,a,b,tr,y,x,tl,hk gpio2=Y-,Y+,X-,X+,start,select,a,b,tr,y,x,tl,hk for 2 (map=5,map=5,6)
## map=5,6 gpio1=gpiox,gpioy,gpioz,.....,gpiou,gpiov gpio2=gpiox,gpioy,gpioz,.....,gpiou,gpiov
# where gpiox,gpioy,gpioz ... are NOT pin numbers on the connector, BUT location gpio numbered as in 
# https://www.raspberrypi-spy.co.uk/wp-content/uploads/2012/06/Raspberry-Pi-GPIO-Layout-Model-B-Plus-rotated-2700x900.png
## Set pin to -1 to disable it
# controllers.gpio.args=map=5,6 gpio=4,17,27,22,10,9,25,24,23,18,15,14,2 gpio2=11,5,6,13,19,26,21,20,16,12,7,8,3
## MCP configuration : GPIO and MCP can be used together. You can mix them.
## map=0x20,0x21 for 2 mcp23017 on i2c bus
#controllers.gpio.args=map=0x20,0x21,5,6 gpio=4,17,27,22,10,9,25,24,23,18,15,14,-1 gpio2=11,5,6,13,19,26,21,20,16,12,7,8,-1



# ------------ D3 - Steam Controllers ------------ #
## Enable steam controller service
controllers.steam.enabled=0


## DB9 Controllers
## Enable DB9 drivers for atari, megadrive, amiga controllers (0,1)
controllers.db9.enabled=0
## db9 arguments
controllers.db9.args=map=1

## Gamecon controllers
## Enable gamecon controllers, for nes, snes, psx (0,1) 
controllers.gamecon.enabled=0
## gamecon_args
controllers.gamecon.args=map=1

## XGaming's XArcade Tankstik and other compatible devices
controllers.xarcade.enabled=1



# ------------ F - Language and keyboard ------------ #
## Set the language of the system (fr_FR,en_US,en_GB,de_DE,pt_BR,es_ES,it_IT,eu_ES,tr_TR,zh_CN)
system.language=en_US
## set the keyboard layout (fr,en,de,us,es)
;system.kblayout=us
## Set you local time
## Select your timezone from : ls /usr/share/zoneinfo/ (string)
;system.timezone=Europe/Paris



# ------------ G - UPDATES ------------ #
## Automatically check for updates at start (0,1)
updates.enabled=1
# Update type : default to stable
updates.type=stable


# ------------ H - HERE IT IS - GLOBAL EMULATOR CONFIGURATION ------------ #
## The global value will be used for all emulators, except if the value
## is redefined in the emulator

## Set game resolution for emulators
## select your mode from the command : tvservice -m [MODE]
## CEA 5 HDMI : 1920x1080 @ 60Hz 16:9, clock:74MHz interlaced 
## CEA 4 HDMI : 1280x720 @ 60Hz 16:9, clock:74MHz progressive
## use 'default' for using the default resolution
## use 'auto' : switches to CEA 4 HDMI if supported, else keep the current resolution
## (string)
global.videomode=CEA 4 HDMI

## Shader set 
## Automatically select shaders for all systems
## (none, retro, scanlines)
global.shaderset=none

## Once enabled, your screen will be cropped, and you will have a pixel perfect image (0,1)
global.integerscale=0

## Set gpslp shader for all emulators (prefer shadersets above). Absolute path (string)
global.shaders=

## Set ratio for all emulators (auto,4/3,16/9,16/10,custom)
global.ratio=auto

## Set smooth for all emulators (0,1)
global.smooth=1

## Set rewind for all emulators (0,1)
global.rewind=1

## Set autosave/load savestate for all emulators (0,1)
global.autosave=0

## Enable retroarchievements (0,1)
## Set your www.retroachievements.org username/password
## Escape your special chars (# ; $) with a backslash : $ => \$
global.retroachievements=0
global.retroachievements.hardcore=0
global.retroachievements.username=
global.retroachievements.password=

## Set retroarch input driver (auto, udev, sdl2)
## If you don't have issues with your controllers, let auto
global.inputdriver=auto

## If you do not want recalboxOS to generate the configuration for all emulators (string)
;global.configfile=/path/to/my/configfile.cfg

## Demo screensaver parameters
## Set the system list from which ES will run random games.
## Empty list or unexisting key means all available systems
global.demo.systemlist=3do,amigacd32,atari2600,atari5200,atari7800,daphne,fba_libretro,fds,gamegear,gba,lynx,mame,mastersystem,megadrive,neogeo,nes,ngpc,o2em,pcengine,sega32x,sg1000,snes
## Default demo game sessions last 90s. Change this value if you want shorter or longer sessions
;global.demo.duration=90

# ------------ I - EMULATORS CHOICES ----------- #
## You can override the global configurations here
## Here is the snes example
;snes.videomode=CEA 4 HDMI
;snes.core=snes9x2010
;snes.shaders=/recalbox/share/shaders/shaders_glsl/mysnesshader.gplsp
;snes.ratio=16/9
;snes.smooth=0
;snes.rewind=1
;snes.autosave=0
;snes.emulator=libretro
;snes.integerscale=0
## If you do not want recalboxOS to generate the configuration for the emulator: 
;snes.configfile=/path/to/my/configfile.cfg

## Default cores for RPi3
snes.core=snes9x2010
gba.core=mgba
mame.core=mame2003
nes.core=fceunext

## NeoGeo emulator 
## You can use pifba or a libretro core (fba2x,libretro)
neogeo.emulator=libretro
## If you set libretro as neogeo.emulator, the line below sets the retroarch core (fbalpha, mame2000)
neogeo.core=fbalpha

## N64 emulator is configured to display a screen with a 640x480 resolution (native n64 resolution)
## So you must use one of these video modes (DMT 4 HDMI,CEA 1 HDMI).
## If your screen is not compatible with one of these video modes, please check the recalbox's wiki.
n64.videomode=DMT 4 HDMI
## If you are using a CRT screen, please change the setting above with this one : 
# n64.videomode=default

## Dreamcast emulator
## Like N64, such a CPU intensive emulator needs a small resolution
## Consider DMT 4 HDMI (640*480) or DMT 9 HDMI (800*600). If you have a black screen on dreamcast, try DMT 9 HDMI here
dreamcast.videomode=DMT 4 HDMI

## Demo screensaver parameters
## Include or exclude a particular system from the demo screensaver
## You may change the global.demo.systemlist key or include/exclude every single system
;snes.demo.include=0
## Set the session duration for a particular system
;snes.demo.duration=90

# ------------ J - NETPLAY PARAMETERS ----------- #
## All these values are handled by Recalbox itself
global.netplay=1
global.netplay.nickname=
global.netplay.port=55435
global.netplay.relay=
global.netplay.systems=fba_libretro,mame,mastersystem,megadrive,neogeo,nes,pcengine,sega32x,sg1000,snes,supergrafx
global.netplay.lobby=http://lobby.libretro.com/list/

## Configurations generated by Recalbox

```

