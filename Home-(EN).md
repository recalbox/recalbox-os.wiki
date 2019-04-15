# Welcome to the recalbox-os wiki!

## Introduction
**RecalboxOS** is the operating system of the recalbox project, an out-of-the-box emulation console based on the Raspberry Pi. Starting from Recalbox 6.0 DragonBlaze,  Odroid XU4 and C2 boards, as well as PC (32 and 64bits) are supported. See http://www.recalbox.com for more information.

**RecalboxOS** uses many awesome existing components, like [EmulationStation2](https://github.com/Aloshi/EmulationStation) as frontend, [piFBA](https://github.com/digitalLumberjack/pifba) and [Retroarch](https://github.com/libretro/RetroArch) as emulators, [RaspberryPI NOOBS](https://github.com/raspberrypi/noobs) as installation/recovery system.

**RecalboxOS** can be resumed to a single word : EASY. We want to provide a very user friendly system. No file configuration, no ssh terminal. Install and play.  
But we also provide an all in one configuration file, named [recalbox.conf](https://github.com/recalbox/recalbox-os/wiki/recalbox.conf-%28EN%29) , that provides fine configuration of all emulators !

### FEATURES ###

- Supports Amstrad CPC, Apple II, Atari 800, Atari 2600, Atari 5200, Atari 7800, AtariST, Channelf,Colecovision, Commodore64, DosBox, Dreamcast, Famicom Disk System, FBA (subset), Game Boy, Game Boy color, Game Boy Advance, Gamecube, Gamegear, Game and Watch, Intellivision, iMame4all (subset), Jaguar, Lynx, NeoGeo, Neogeo CD, NeoGeo Pocket,NeoGeo Pocket Color Master System, Megadrive (Genesis), MSX1/2, Nds, NES, N64, Oric/Atmos, PCEngine, PCEngine Cd, Pcx, Pc-98, Playstation, Pokémon Mini, Psp, Sattellaview, Sam Coupe, Sega Cd, Sega 32X, Sega SG1000, ScummVM, Supergrafx, Super Nintendo, Vectrex, Videopac, VirtualBoy, Wonderswan, ZX Spectrum, X68000 ! See [here](https://github.com/recalbox/recalbox-os/wiki/Board-Compatibility-(EN)) for more details
- Build with [buildroot](https://github.com/recalbox/recalbox-os/wiki/Compilation-and-Modifications-%28EN%29), so the root file system is only 200MB compressed.
- Rescue system based on [NOOBS](https://www.raspberrypi.org/downloads/noobs/) : reinstall directly from your SD card or get the last version from the web
- Wifi support
- Online update 
- Network access to ROM folder, screenshots, saves, configuration file (via SAMBA and HTTP-Webfrontend)
- Controller configuration in the frontend: configure once, play everywhere
- Built-in controller support for PS3, Xbox360, 8BitDo and Bluetooth (associate a controller and play)
- Packaged GPIO drivers, for arcade controls, or original Nes, Snes, Megadrive, PSX controllers, XinMo 2 players
- [Miroof's Virtual Gamepad](https://github.com/miroof/node-virtual-gamepads) support (use your phone as a controller)
- Frontend based on the great EmulationStation2 by Aloshi
- Background frontend music
- Favorites feature (mark your games as favorites and hide others)
- English, French, Spanish, German, Italian and Portugues, maybe other to come if you participate
- FBA optimized version with 4 player support
- Demo-mode : launches random game as standby screen !!
- Netplay Retrogaming up to 4 simultaneous players

Next : [[Installation|Installation-(EN)]]