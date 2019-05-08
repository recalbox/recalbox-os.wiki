Cet ordinateur est émulé par le core libretro [theodore](https://github.com/Zlika/theodore).
Ce core est également capable d'émuler d'autres modèles de la gamme MOTO (TO8, TO8D, TO9, TO9+, MO5 depuis la version 6.0 de recalbox, MO6 et Olivetti Prodest PC128 depuis la version 6.1 de recalbox).

# Extensions de fichiers supportées
Les extensions suivantes sont supportées :
* .fd (disquette)
* .sap (disquette)
* .k7 (cassette)
* .rom (cartouche)
* .m7 (cartouche)
* .m5 (cartouche)

# Utilisation
Par défaut, le type d'ordinateur émulé dépend du nom du fichier utilisé. Par exemple, super-tennis-fil_mo5.k7 provoquera l'émulation du MO5 (si le fichier ne contient pas le nom d'une des machines émulées, l'émulateur basculera en mode TO8 par défaut). Il est possible de forcer le type de machine émulée via une option dans RetroArch.

Les jeux ne démarrent pas automatiquement au chargement de la machine. Sur les ordinateurs Thomson, il est en effet nécessaire d'appuyer sur une (ou plusieurs) touche(s) du clavier pour lancer un programme. Afin de faciliter l'utilisation de l'émulateur à la manette, le bouton "Start" de la manette (depuis la version 6.0 de recalbox, les versions précédentes utilisaient le bouton "B") essaye de lancer le jeu en choisissant une méthode qui dépend de l'ordinateur émulé ainsi que du type de média inséré (cf. [fichier README de Theodore](https://github.com/Zlika/theodore/blob/master/README-FR.md#video_game-correspondance-des-boutons-de-la-manette)). En cas d'échec, il faut essayer une autre méthode via le clavier ou le clavier virtuel (cf. plus bas).

# Manettes
Mise à part le bouton "A" ou "B" de la manette qui permet d'émuler l'unique bouton des joysticks pour Thomson, les autres boutons de la manette sont utilisés pour la fonctionnalité de "clavier virtuel". Cette fonctionnalité permet de jouer facilement à la plupart des jeux sans avoir besoin d'un clavier réel.

Bouton | Description
-------|------------
A | Bouton "Action" (versions de recalbox <= 6.0)
B | Touche "B" du clavier (cf. chapitre "Utilisation") (versions 18.xx.xx de recalbox uniquement)<br>Bouton "Action" (à partir de recalbox 6.1)
X | Clavier virtuel : défilement vers le haut
Y | Clavier virtuel : défilement vers le bas
Start | (Versions 18.xx.xx de recalbox) Clavier virtuel : appui sur la touche<br>(A partir de la version 6.0 de recalbox) Démarrage du jeu
Select | (Versions 18.xx.xx de recalbox) Clavier virtuel : défilement vers le haut<br>(A partir de la version 6.0 de recalbox) Clavier virtuel : appui sur la touche

L'ordre des touches du clavier virtuel est le suivant : chiffres (0->9), lettres (A->Z), "Espace", "Entrée".