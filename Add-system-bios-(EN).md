Some emulators need bios in order to emulate games properly. If you want to add bios in your system, open the bios samba shared folder or directly go to /recalbox/share/bios/

To check the md5sum of your bios see [[Check MD5 checksum|Check MD5 checksum-(EN)]]

Your bios name and MD5 CRC must correspond to the following list: 

```
- Sega 32X :
6a5433f6a132a2b683635819a6dcf085  32X_G_BIOS.BIN
f88354ec482be09aeccd76a97bb75868  32X_M_BIOS.BIN
7f041b6a55cd7423a6c08a219335269e  32X_S_BIOS.BIN

- Sega DREAMCAST :
e10c53c2f8b90bab96ead2d368858623  dc_boot.bin
d6e11a23f1fa01cddb5dfccf7e4cc8d7  dc_flash.bin
optional:
d552d8b577faa079e580659cd3517f86  dc_boot.bin (region free)
74e3f69c2bb92bc1fc5d9a53dcf6ffe2  dc_flash.bin (region free)

- Sega MEGA CD  (picodrive) :
854b9150240a198070150e4566ae1290  us_scd2_9306.bin
d8b8b720dea6c6ba25c309ed633930f4  eu_mcd2_9306.bin
bdeb4c47da613946d422d97d98b21cda  jp_mcd1_9112.bin

- Sega MEGA CD  (genesisplusgx) :
bios_CD_U.bin
bios_CD_E.bin
bios_CD_J.bin


- FAMICOM DISK SYSTEM :
ca30b50f880eb660a320674ed365ef7a  disksys.rom


- PLAYSTATION :
924e392ed05558ffdb115408c263dccf  SCPH1001.BIN

- MEDNAFEN_PSX (X86/X86_64) :
8dd7d5296a650fac7319bce665a6a53c  scph5500.bin
490f666e1afb15b7362b406ed1cea246  scph5501.bin
32736f17079d0b2b7024407c39bd3050  scph5502.bin


- GAME BOY ADVANCE (mgba):
a860e8c0b6d573d191e4ec7db1b1e4f6  gba_bios.bin

- GAME BOY COLOR (mgba) :
dbfce9db9deaa2567f6a84fde55f9680  gbc_bios.bin

- GAME BOY (mgba):
32fbbd84168d3482956eb3c5051637f5  gb_bios.bin

- SUPER GAME BOY (mgba):
d574d4f9c12f305074798f54c091a8b4  sgb_bios.bin

- SATELLAVIEW (snes9x):
fed4d8242cfbed61343d53d48432aced  BS-X.bin
(Rename „BS-X - Sore wa Namae o Nusumareta Machi no Monogatari (Japan) (Rev 1)“)
There is an english (patched) version called „BS-X BIOS (English) [No DRM] [2016 v1.3]“ wich can be renamed and used too.


- SUFAMI TURBO (snes9x):
d3a44ba7d42a74d3ac58cb9c14c6a5ca  STBIOS.bin
(Sufami Turbo (Japan))

- PCENGINE CD :
ff1a674273fe3540ccef576376407d1d  syscard3.pce

- NEC PC-FX : 
08e36edbea28a017f79f8d4f7ff9b6d7  pcfx.rom

- NEC PC-98 : 
Bios files must be placed in a subfolder named "np2kai"

7da1e5b7c482d4108d22a5b09631d967  np2kai/font.bmp
38d32748ae49d1815b0614970849fd40  np2kai/FONT.ROM
cd237e16e7e77c06bb58540e9e9fca68  np2kai/bios.rom
72ea51443070f0e9212bfc9b793ee28e  np2kai/itf.rom
524473c1a5a03b17e21d86a0408ff827  np2kai/sound.rom
d94546e70f17fd899be8df3544ab6cbb  np2kai/2608_bd.wav
d71004351c8bbfdad53b18222c061d49  np2kai/2608_sd.wav
593cff6597ab9380d822b8f824fd2c28  np2kai/2608_top.wav
08c54a0c1f774a5538a848a6665a34b4  np2kai/2608_hh.wav
96a4ead13f364734f79b0c58af2f0e1f  np2kai/2608_tom.wav
465ea0768b27da404aec45dfc501404b  np2kai/2608_rim.wav

- MSX :
d6dedca1112ddfda94cc9b2e426b818b  CARTS.SHA
85b38e4128bbc300e675f55b278683a8  CYRILLIC.FNT
80dcd1ad1a4cf65d64b7ba10504e8190  DISK.ROM
af8537262df8df267072f359399a7635  FMPAC16.ROM
6f69cc8b5ed761b03afd78000dfb0e19  FMPAC.ROM
c83e50e9f33b8dd893c414691822740d  ITALIC.FNT
febe8782b466d7c3b16de6d104826b34  KANJI.ROM
2183c2aff17cf4297bdb496de78c2e8a  MSX2EXT.ROM
7c8243c71d8f143b2531f01afa6a05dc  MSX2PEXT.ROM
6d8c0ca64e726c82a4b726e9b01cdf1e  MSX2P.ROM
ec3a01c91f24fbddcbcab0ad301bc9ef  MSX2.ROM
6418d091cd6907bbcf940324339e43bb  MSXDOS2.ROM
aa95aea2563cd5ec0a0919b44cc17d47  MSX.ROM
403cdea1cbd2bb24fae506941f8f655e  PAINTER.ROM
279efd1eae0d358eecd4edc7d9adedf3  RS232.ROM

- LYNX :
fcd403db69f54290b51035d82f835e7b  lynxboot.img

-ATARI 7800 :
0763f1ffb006ddbe32e52d497ee848ae  7800 BIOS (U).rom   
   
-ATARI ST : 
b2a8570de2e850c5acf81cb80512d9f6  tos.img   

-ODYSSEY2/VIDEOPAC :
562d5ebf9e030a40d6fabfc2f33139fd  o2rom.bin   

-Nintendo DS (X86/X86_64 Only) :
df692a80a5b1bc90728bc3dfc76cd948  bios7.bin
a392174eb3e572fed6447e956bde4b25  bios9.bin
e45033d9b0fa6b0de071292bba7c9d13  firmware.bin

- PANASONIC 3DO :
51f2f43ae2f3508a14d9f56597e2d3ce  panafz10.bin

- Mattel Intellivision :
62e761035cb657903761800f4437b8af  exec.bin
0cd5946c6473e42e8e4c2137785e427f  grom.bin

- FAIRCHILD CHANNEL F :
da98f4bb3242ab80d76629021bb27585  sl31254.bin
ac9804d4c0e9d07e33472e3726ed15c3  sl31253.bin (only one of these
95d339631d867c8f1d15a5f2ec26069d  sl90025.bin  two is needed)

- POKÉMON MINI :
1e4fb124a3a886865acb574f388c803d  bios.bin
``` 

- Neo-Geo : 
If you want play to Neo-Geo's games, you need to add bios inside the rom folder associated to the emulator used.

Bios name and checksum must the same as below (examples, neogeo.zip should come from the required romset version): 

```
FBA and FBA Libretro
798e5538be8b6557e7c4529f52d2938c  neogeo.zip
Mame (Pimame4all)
12f370a3fc42c3e413c4a0771d6d089f  neogeo.zip

``` 
- Neo-Geo CD: 
If you want play to Neo-Geo CD's games, you need to add `neogeo.zip` and `neocdz.zip` inside the bios folder.