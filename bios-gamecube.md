bonjour je vous propose un tuto pour avoir le bios GameCube au démarrage de vos jeux !!

* monter votre Recalbox en mode écriture:

 connecter vous en [ssh ](https://www.youtube.com/watch?v=Bt4aHZ2Xo2g) puis une fois log:

 `mount -o remount, rw /`

* aller dans le dossier /usr/share/dolphin-emu/sys/GC crée trois dossiers:

 `cd /usr/share/dolphin-emu/sys/GC/ & mkdir USA & mkdir JAP & mkdir EUR`

* copier vos bios dans le bon dossier :

    `0cdda509e2da83c85bfe423dd87346cc` `IPL.bin` = Europe bios

    `fc924a7c879b661abc37cec4f018fdf3` `IPL.bin` = Japan bios

    `339848a0b7c2124cf155276c1e79cbd0` `IPL.bin` = USA bios

tous nommer de la même façon (`IPL.bin`)
ce qui donne :

```
|---- EUR ---- IPL.bin--(0cdda509e2da83c85bfe423dd87346cc)
|
|
|---- JAP ---- IPL.bin--(fc924a7c879b661abc37cec4f018fdf3)
|
|
|---- USA ----IPL.bin--(339848a0b7c2124cf155276c1e79cbd0)

```
   
* lancer un jeux gamecube puis en jeu a l'aide de votre clavier faites: `alt+p`
* avec votre manette: `hotkey+r2`
* le menu Dolphin s'ouvre cliquer sur: `Stop` (dans le menu du haut) pour arrêter le jeu en arrière plan
* puis sur `Graphique`
* cliquer sur l'onglet `Hacks`
* et enfin décocher `Disable` (External frame Buffer (XFB))
* une fois terminer quitter l’émulateur avec `hotkey+a`

maintenant au démarrage le bios apparaît !!

il permet la gestion des sauvegardes comme sur la console original!!