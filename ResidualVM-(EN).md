## What is ResidualVM ?

**ResidualVM** is a sister project of **ScummVM**. It allows you to play to games which are not (and probably never) supported by ScummVM. For instance, the games using the **GrimE** game engine.  
Three games are currently compatible with this emulator:
**Grim Fandango**, **Escape from Monkey Island** and **Myst III - Exile**.

## How do I play ResidualVM games in Recalbox ?
ResidualVM has been added as a second emulator of ScummVM system. The switch between ScummVM and ResidualVM is automatic.  
Indeed, the way to add new games is the same as for ScummVM. The only difference is the file extension to use.  
Once your game inside the `/recalbox/share/roms/scummvm` folder, you have to name your shortcut file as **gameShortName.residualvm** instead of gameShortName.scummvm (for example grim.residualvm to add Grim Fandango).
Recalbox will automatically select and use the right emulator.

If you need more information about this new emulator, please read the [ResidualVM documentation](http://www.residualvm.org/documentation/).

## Which games are compatible ?
You will find the complete [compatibility list](http://www.residualvm.org/compatibility/) on the ResidualVM site.

But note that, for the moment, **Escape from Monkey Island** stuck after the introduction on RPI plateforms.

## Controls
For games which were only playable with a mouse (**Myst 3**), the controls are the same than in [[ResidualVM-(EN)]]. Check that page for more information.

For games playable with joystick, controls are not standardized. Check this table for more information:

| Control | Grim Fandango |
|:-------:|---------------|
| ![Left joystick](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/joystick_left.png) | Move Manny | 
| ![B Button](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_b.png) | Look |
| ![A Button](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_a.png) | Use/Talk |
| ![Y Button](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_y.png) | Pick up/Pick down |
| ![X Button](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_x.png) | Inventory |
| ![Select button](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_select.png) | Virtual keyboard |
| ![Start button](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_start.png) | Game menu |
| ![Left shoulder](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_l.png) | Skip cutscene |
| ![Right shoulder](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_r.png) | Run |
| ![R3](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_r3.png) | Skip dialog/Turn head |