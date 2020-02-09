If you do not see your PC it's not been tested (Please fill in the information in the table or tell the Staff)

Please specify the brand and the specific model, if it's an assembled PC just specify the CPU and GPU.
Don't hesitate to add details about overall performances you have with your configuration in the "notes" section.

If you had any problem or any comment, put it in the notes section too.

# PC Model
| Name                  | Status             | Recalbox version | Notes                                        | 
| :-------------------- | :----------------: | :--------------: | :------------------------------------------: |
| ASUS FX505DT | :x: | 6.1.1 | Kernel Panic on Boot |
| HP Slim Desktop 270-P026 i3-7100T | :white_check_mark: | 18.07.13  | 100% Compatible         |
| Dell Optiplex 390 i5-2400 3.10GHz | :white_check_mark: | 6.0 DragonBlaze   | 100% Compatible         |
| Dell Optiplex 990 i3 2100         | :white_check_mark: | 13.07.18  | 100% Compatible         |
| Dell OptiPlex 3010 i5 3.20GHz | :white_check_mark:  | 6.0 DragonBlaze  | 100% Compatible |
| Dell Optiplex 3020 micro i3 4150T | :white_check_mark: | 6.0 DragonBlaze  | 100% Compatible         |
| Intel NUC7i3BNK                   | :white_check_mark: | 4.1       | BIOS 0036:OK / BIOS 0052:No temp probe |
| Taichi Z270 + I5 7500             | :white_check_mark: | 4.1       | Around 60 FPS for all console on x64   |
| Intel NUC6I7KYK                   | :white_check_mark: | 4.1       | Around 60 FPS for all console on x64 , latest bios 0050, all hardware is ok: CPU Core i7-6770HQ, graphics Intel IRIS PRO 580 fully supported, wifi, bluetooth, sound, usbs, SSD SATA Samsung 1TB, all ok! |
| Laptop 17.3" MSI GP72M 7RDX-871XFR | :white_check_mark:| 4.1       | Around 60 FPS for all console on x64 version with defaults parameters, latest bios flashed, all hardware is ok: CPU Core i7-7700HQ, graphics Intel HD Graphics 630 fully supported, wifi, bluetooth, sound (on laptop speakers+headphones+HDMI), usbs, SSD SATA Samsung 1TB, all ok! Since it have a battery no interrupted game! (only drawback no support for the GPU Nvidia GTX 1050 yet due to the current used linux kernel)|
| ZOTAC ZBOX Nano AD10             | :white_check_mark: | 4.1         | Wii/NGC ok but not playable |

# Apple Mac Model
| Name                  | Status             | Recalbox version | Notes                                        | 
| :-------------------- | :----------------: | :--------------: | :------------------------------------------: |
| MacBook Pro (13-inch, Early 2011)  | :white_check_mark: | 4.1              | 100% Compatible         |
| iMac (21.5-inch, Mid 2011)  | :white_check_mark: | 4.1              | 100% Compatible, some minor graphic bugs on the menu         |
| Mac Pro (Late 2013)  | :x: | 4.1              | Not Working. Can't even boot         |

# CPU
| Name                | Status             | Recalbox version | Notes                                        |
| :-----------------: | :----------------: | :--------------: | :------------------------------------------: |
| Intel Core i3-4150T 3.00GHz |:white_check_mark:| 6.0 DragonBlaze    |  Around 60 FPS for all console on x64 version with defaults parameters dolphin work great with default parameters  |
| Intel Core i3-7100T  | :white_check_mark: | 18.07.13        | Around 60 FPS for all console on x64 version with defaults parameters |
| Intel Core i3-7100U | :white_check_mark: | 4.1              |                                              |
| Intel Core i5 2400 3.10 GHz | :white_check_mark: | 4.1              | Working fine for all emulators except for gamecube's and wii's emulators (best perfomance with graphics card)|
| Intel Core i5-3470 3.20GHz | :white_check_mark: | 6.0 DragonBlaze ||
| Intel Core i5-3570K 3.40 GHz |:white_check_mark:|  6.0 DragonBlaze   |Around 60 FPS for all console on x64 version with defaults parameters|
| Intel Core i5-4200H 3.40GHz | :white_check_mark: | 6.1 DragonBlaze ||
| Intel Core i5 4570S | :white_check_mark: | 4.1              |                                              |
| Intel Core i5-6500  | :white_check_mark: | 4.1              |                                              |
| Intel Core i5-7500  | :white_check_mark: | 4.1              |                                              |
| Intel Core i7 2600 | :white_check_mark: | 6.0 DragonBlaze   |GameCube and Wii slow fps - PSP random fps|
| Intel Core i7 2600K | :white_check_mark: | 4.1              | Around 60 FPS for all console on x64 version with defaults parameters |
| Intel Core i7-4790K 5GHz | :white_check_mark: | 6.1 DragonBlaze ||
| Intel Core i7-6770HQ | :white_check_mark: | 4.1              | Around 60 FPS for all console on x64 version with defaults parameters |
| Intel Core i7-7700HQ | :white_check_mark: | 4.1              | Around 60 FPS for all console on x64 version with defaults parameters |
| Intel Pentium G2130 3.20GHZ | :white_check_mark: | 4.1              |  |
| Intel Pentium G4600 3.60Ghz | :white_check_mark: | 18.04.20              | Around 60 FPS for all console on x64 version with defaults parameters |
| AMD X2 4850B        | :white_check_mark: | 4.1              |                                              |

# GPU
A few notes as of Recalbox 18.04.20 (at the time this is written):
* **NVIDIA**: According to the [nouveau features page](https://nouveau.freedesktop.org/wiki/FeatureMatrix/) ([NVidia codenames](https://nouveau.freedesktop.org/wiki/CodeNames/)) + Recalbox current Nouveau driver (1.0.13), GPUs up to Maxwell (I.E. Geforce 750 - 900) _should_ be supported
* **Intel**: their [source code website](https://cgit.freedesktop.org/xorg/driver/xf86-video-intel/tree/?id=b57abe20e81f4b8e4dd203b6a9eda7ff441bc8ce) at the current Recalbox version isn't very explicit regarding supported GPUs
* **AMD**: same problem as the Intel driver, have fun [browsing their source code](https://cgit.freedesktop.org/xorg/driver/xf86-video-amdgpu/tree/?h=xf86-video-amdgpu-1.4.0)

Please keep in mind a GPU driver is not enough, the kernel must also be able to handle the device.

| GPU Intel             | Status             | Recalbox version | Notes                                        | 
| :-------------------- | :----------------: | :--------------: | :------------------------------------------: |
| Intel® Iris™ Plus Graphics 620 | :white_check_mark: | 4.1             |                                           |
| Intel® Iris™ Pro Graphics 580 | :white_check_mark: | 4.1              | Around 60 FPS for all console on x64 version with defaults parameters |
| Intel® HD Graphics 630         | :white_check_mark: | 4.1             | Around 60 FPS for all console on x64 version with defaults parameters |
| Intel® HD Graphics 3000         | :white_check_mark: | 4.1            | Around 60 FPS for all console on x64 version with defaults parameters |
| Intel® HD Graphics 4400 | :white_check_mark: | 6.0 DragonBlaze | Around 60 FPS for all console on x64 version with defaults parameters |
| Intel® HD Graphics 4600        | :white_check_mark: | 4.1             | Around 60 FPS for all console on x64 version with defaults parameters |
| Intel® HD Graphics 4600        | :x: | 6.1 DragonBlaze             | Menu Ok but Nes/Snes unplayable with core I5 |
|Intel® HD Graphics 4850 |:white_check_mark: | 6.0 DragonBlaze      | Around 60 FPS for all console on x64 version with defaults parameters |

| GPU Nvidia            | Status             | Recalbox version | Notes                                        | 
| :-------------------- | :----------------: | :--------------: | :------------------------------------------: |
| NVIDIA GeForce GTX 460 | :x: | 18.04.20              | Not Working. Can't even boot. Add Grub Option `nomodeset` but the menu is very slow and unplayable |
| NVIDIA GeForce GTX 550M | :white_check_mark: | 6.0 DragonBlaze   | Works very well with gamecube  |
| NVIDIA Geforce GTX 660        |  :x:  | 13.07.18 | Not Woking ( Slow menu )
| NVIDIA GeForce GTX 750         | :white_check_mark: | 4.1              |                                              |
| NVIDIA GeForce GTX 750TI | :x: | 4.1              | Not working (menu is very slow and unplayable) |
| NVIDIA GeForce GTX 780 | :white_check_mark: | 6.0 DragonBlaze   | GameCube and Wii slow fps  -  PSP random fps  -  the menu normally works  |
| NVIDIA GeForce GTX 850M | :white_check_mark: | 6.1 DragonBlaze   |  |
| NVIDIA GeForce GTX 980 Zotac        | :white_check_mark: | 4.1              | Around 60 FPS for all console on x64 version with defaults parameters |
| NVIDIA GeForce GT 1030 | :x: | 4.1              | Not working (menu is very slow and unplayable) |
| NVIDIA GeForce GTX 1050Ti | :x: | 18.07.13              | Not working (menu is very slow and unplayable) |
| NVIDIA GeForce GTX 1070 | :white_check_mark: | 6.1 DragonBlaze   | Works very well (with my I7 4790K@5Ghz  |
| NVIDIA GeForce 7500LE | :x: | 4.1  | Not working (menu is very slow and unplayable FPS<=5) |
| Winfast A380DDR 64Mb (agp) | :x: | 4.1  | Not Working. Can't even boot |
| ASUS V9250 128 Mb (AGP) | :x: | 4.1  | Not working (menu is very slow and unplayable FPS<=10 ES and missing images) |

* since version 6.1 Dragon Blaze Nvidia proprietary drivers are included (was previously [unofficialy added to 6.0](https://forum.recalbox.com/topic/15914/non-officiel-recalbox-pc-x86_64-avec-les-drivers-nvidia) and very compatible)

| GPU AMD               | Status             | Recalbox version | Notes                                        | 
| :-------------------- | :----------------: | :--------------: | :------------------------------------------: |
| AMD Radeon HD 4850 512mo | :white_check_mark: | 6.0 Rc3 | work with CPU intel i5-3570K |
| AMD Radeon HD 4890 1Go | :white_check_mark: | 4.1 |
| AMD Radeon HD 6750M         | :white_check_mark: | 4.1 | some minor graphic bugs on the menu |
| AMD Radeon HD 7970 3G | :x: | 18.04.20              | Not working (menu is very slow and unplayable) |
| AMD Radeon HD 8280E | :x: | 18.07.13              | Not working (menu is very slow and unplayable) |
| AMD Radeon Rx 480 8gb | :x: | 6.0 RC2              | Not working (menu is very slow and unplayable) |
| AMD Vega11 (R5-2400G) | :x: | 6.0                  | Not working (menu is very slow and unplayable) |
| AMD Radeon R9 200 | :x: | 6.1                  | Not working (menu is very slow and unplayable) |
