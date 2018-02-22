La PlayStation (プレイステーション, Purei Sutēshon) est une console cinquième génération, produite par Sony Computer Entertainment à partir de 1994.

| Emulateur | BIOS | Roms dossier | Roms extension |
| :---: | :---: | :---: | :---: |
| [libretro-pcsx-rearmed](https://github.com/libretro/pcsx_rearmed) | SCPH1001.BIN | /recalbox/share/roms/psx  | .zip, .iso, .bin & .cue, .bin.ecm, .m3u, .img, .pbp |

## BIOS

Le fichier SCPH1001.BIN n'est pas inclus dans la version de base de recalbox. Bien que les jeux fonctionne sans, il est conseillé d'ajouter ce ficher à vos BIOS afin d'améliorer les performances.

Placer le fichier **SCPH1001.BIN** dans
```
/recalbox/share/bios
```

## Emulateur

[libretro-pcsx-rearmed](https://github.com/libretro/pcsx_rearmed) est un fork de [pcsx-rearmed](https://github.com/notaz/pcsx_rearmed). Cette version a été créé dans le buts d'améliorer les performances au départ pour l'ordinateur de poche Pandora, mais ensuite utilisable sur d'autres appareils comme le Raspberry Pi.