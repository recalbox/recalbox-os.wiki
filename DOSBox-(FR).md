### Qu'est-ce que DOSBox ?
DOSBox est un émulateur capable d'émuler un ordinateur **PC compatible IBM** tournant sous le système d'exploitation **DOS**. Plusieurs types de cartes graphiques ou sonores peuvent être émulées.

Cela permet de jouer à d'anciens jeux PC sur Recalbox.

### Quelle version de DOSBox est fournie avec Recalbox ?
Bonne question: la dernière version officielle de DOSBox est la 0.74 (datant de mai 2010).  
Heureusement, les développements continuent dans une version SVN pour corriger les bugs ou améliorer l'émulateur.

La version comprise dans Recalbox est la **version SVN**, complétée par certaines améliorations:
* Utilisation de SDL2 pour améliorer les performances graphiques
* Support des joysticks jusqu'à 8 axes, pour des questions de mapping (tous les axes, hats et boutons sont désormais mappables).
* Permet d'émuler une souris (mouvements et boutons) à partir du clavier ou d'un joystick
* Permet l'affichage d'un clavier virtuel (pour des systèmes sans clavier ni souris)

### Comment émuler des jeux DOS dans Recalbox ?
Lisez cette [page](https://github.com/recalbox/recalbox-os/wiki/Comment-utiliser-DOSBox-pour-%C3%A9muler-des-jeux-DOS) du Wiki.

### Comment utiliser le clavier virtuel ?
Par défaut, le clavier virtuel s'ouvre avec Ctrl-F2.  
Mais un nouveau bouton est disponible dans le mapper (Ctrl-F1 > _Virt Keyb_) pour l'associer à une autre événement (clavier, souris ou joystick).

Une fois ouvert, utilisez la souris ou le joystick pour sélectionner et actionner les touches:
* Utiliser le bouton gauche de la souris ou le premier bouton du joystick simule une simple pression-relâcher de la touche.
* Utiliser le bouton droit de la souris ou le second bouton du joystick simule une pression maintenue de la touche  (la touche devient plus foncée). Cliquez à nouveau avec n'importe quel bouton de la souris ou du joystick pour la relâcher.  
Cela permet de réaliser des combinaisons avec Shift, Ctrl ou Alt.

Finalement, appuyez sur le bouton V vert pour fermer le clavier virtuel et envoyer les événements à DOSBox.
Il est aussi possible de presser la croix rouge pour annuler les événements et fermer le clavier virtuel.

Notes additionnelles:
1. Si vous utilisez un fichier de mapping existant, la combinaison par défaut Ctrl-F2 ne sera pas configurée
2. Si vous quittez le clavier virtuel avec une touche maintenue, cet événement sera constamment envoyé à DOSBox, jusqu'à ce que vous ouvriez à nouveau le clavier virtuel !
3. Tous les mappings configurés du joystick ou de la souris seront ignorés tant que le clavier virtuel est ouvert

