## What is SCUMM?
**Script Creation Utility for Maniac Mansion** (SCUMM) is a video game engine developed at Lucasfilm Games, later renamed LucasArts, to ease development on their first graphic adventure game Maniac Mansion (1987). It was subsequently used as the engine for later LucasArts adventure games.

It falls somewhere between a game engine and a programming language, allowing designers to create locations, items and dialogue sequences without writing code in the language in which the game source code ends up. This also allowed the game's script and data files to be cross-platform, i.e., re-used across various platforms. SCUMM is also a host for embedded game engines such as the Interactive MUsic Streaming Engine (iMUSE), the INteractive Streaming ANimation Engine (INSANE), CYST (in-game animation engine), FLEM (places and names object inside a room), and MMUCUS. SCUMM has been released on these platforms: 3DO, Amiga, Apple II, Atari ST, CDTV, Commodore 64, Fujitsu FM Towns & Marty, Apple Macintosh, Nintendo Entertainment System, DOS, Microsoft Windows, Sega CD (Mega-CD), and TurboGrafx-16/PC Engine.

## What is ScummVM?
ScummVM is a program which allows you to run certain classic graphical point-and-click adventure games, provided you already have their data files. The clever part about this: ScummVM just replaces the executables shipped with the games, allowing you to play them on systems for which they were never designed!

## How do I play SCUMM Games in Recalbox?

To add a Scummvm game, create a folder with the name of the game followed by the ".scummvm" extension and copy files of the game in it. In this folder, you will have to add a single file, named [gameshortname].scummvm

You can find short names for all supported games at http://scummvm.org/compatibility/

Tip: Add the `Game Full Name` from the previous site inside [gameshortname].scummvm for the scraper to detect it easily.

For example, you can copy the game "Broken Sword" in the directory "Broken Sword 1.scummvm" under the scummvm directory. In this folder create a file named sword1.scummvm

```
scummvm
|- Broken Sword 1.scummvm
|  |- sword1.scummvm
|  |- ... other files of the game
```

The name of your directory will be displayed as the name of the game in Recalbox menu. Selecting it will start the game.

You can quit the game and get Scummvm options by using the *Ctrl* + *F5* shortcut.

## Are all SCUMM Games compatible?
Please see the [Compatibility List](<http://scummvm.org/compatibility/>) on the ScummVM website that contains an up to date list of which games work, and how well they work.

## Controls
Since Recalbox v6, the controls have been standardized in ScummVM:

| Control | Definition |
|:-------:|------------|
| ![Left joystick](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/joystick_left.png) | Mouse cursor movement |
| ![Right shoulder](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_r.png) + ![Left joystick](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/joystick_left.png) | Precise mouse cursor movement |
| ![B Button](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_b.png) | Standard action (left button of the mouse) |
| ![A Button](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_a.png) | Alternate action (right button of the mouse) |
| ![Y Button](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_y.png) | Skip dialog (period key) |
| ![Right shoulder](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_r.png) + ![Y Button](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_y.png) | Pause (space key) |
| ![X Button](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_x.png) | Skip cutscene (escape key) |
| ![Select button](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_select.png) | Virtual keyboard |
| ![Start button](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_start.png) | ScummVM menu |
| ![Left shoulder](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_l.png) | Game menu |
| ![Up](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/dpad_up.png) | Up |
| ![Right shoulder](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_r.png) + ![Up](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/dpad_up.png) | Up+Right |
| ![Down](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/dpad_down.png) | Down |
| ![Right shoulder](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_r.png) + ![Down](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/dpad_down.png) | Down+Left |
| ![Left](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/dpad_left.png) | Left |
| ![Right shoulder](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_r.png) + ![Left](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/dpad_left.png) | Up+Left |
| ![Right](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/dpad_right.png) | Right |
| ![Right shoulder](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_r.png) + ![Right](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/dpad_right.png) | Down+Right |

## How to configure Roland MT-32 emulation for ScummVM games?
Some games which contain MIDI music data also have improved tracks designed for the MT-32 sound module. ScummVM can now emulate this device, however you must provide original MT-32 ROMs to make it work.

#### Activate the Roland MT-32 emulator in scummvm
* You will need to manually edit your ScummVM configuration file (`/recalbox/share/system/.config/scummvm/scummvm.ini` or .scummvmrc) and add following lines in `[scummvm]` section:
 ```
 mt32_device=mt32
 music_driver=mt32
 ```

* Or Use the ScummVM Gui

1. launch an scummVM game
1. Press F5
1. Return to launcher
1. Options
1. Audio tab
1. Set Preferred device to MT32 emulator
1. MT-32 tab_****___
1. Set MT-32 Device to MT-32 Emulator
1. Apply, ok
1. Quit.


#### Copy the MT32 and MT32 CM-32L ROMS
You have to copy MT32 ROMs (**MT32_CONTROL.ROM**, **MT32_PCM.ROM**, **MT32_PCM.ROM**, CM32L_CONTROL.ROM) in one directory.

* You can copy them directly to the scummvm folder: **/usr/share/scummvm**. You will need to mount the partition in RW mode to do that.

* You can also simply copy the four ROM files in the game directory.

* If you want to use a different folder like for instance /recalbox/share/bios.
You will need to edit your ScummVM configuration file (`/recalbox/share/system/.config/scummvm/scummvm.ini` or .scummvmrc) and add following lines in `[scummvm]` section:
```
extrapath=/recalbox/share/bios
```

You have to use ROM files supported by ScummVM, for instance with following MD5 signature:
```
5626206284b22c2734f3e9efefcd2675  MT32_CONTROL.ROM
89e42e386e82e0cacb4a2704a03706ca  MT32_PCM.ROM
BFFF32B6144C1D706109ACCB6E6B1113  CM32L_CONTROL.ROM
08CDCFA0ED93E9CB16AFA76E6AC5F0A4  CM32L_PCM.ROM

```