## Qu'est-ce que ResidualVM ?
**ResidualVM** est un projet frère de **ScummVM**. Il permet de jouer aux jeux qui ne sont pas (et probablement jamais) supportés par ScummVM. Par exemple, les jeux utilisant le moteur **GrimE**.  
Trois jeux sont pour le moment supportés par cet émulateur: **Grim Fandango**, **Escape from Monkey Island** et **Myst III - Exile**.

## Comment jouer à des jeux ResidualVM sur Recalbox ?
ResidualVM a été ajouté comme un second émulateur au système ScummVM. Le changement entre ScummVM et ResidualVM est automatique.  
En effet, la façon d’ajouter des jeux dans votre Recalbox est la même que pour ScummVM. La seule différence concerne l'extension du fichier à utiliser.  
Une fois votre jeu copié dans le répertoire `/recalbox/share/roms/scummvm`, vous devez nommer le fichier de raccourci **gameShortName.residualvm** à la place de gameShortName.scummvm (par exemple, grim.residualvm pour Grim Fandango). Recalbox sélectionnera alors automatiquement le bon émulateur.

Si vous désirez plus d'informations, merci de consulter la [documentation ResidualVM](http://www.residualvm.org/documentation/).

## Quels jeux sont compatibles ?
Vous trouverez la [liste complète de compatibilité](http://www.residualvm.org/compatibility/) sur le site ResidualVM.

Notez bien que, pour le moment, **Escape from Monkey Island** coince après l'introduction sur les plateformes RPI.

## Contrôles
Pour les jeux jouables uniquement avec une souris (**Myst 3**), les contrôles sont identiques à ceux de [[ScummVM-(FR)]]. Consultez cette page pour plus d'informations.

Pour les jeux jouables au joystick, les contrôles ne sont pas standards. La table suivante donne les détails pour chaque jeu:

| Contrôle | Grim Fandango |
|:-------:|---------------|
| ![Joystick gauche](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/joystick_left.png) | Déplacer Manny | 
| ![Bouton B](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_b.png) | Regarder |
| ![Bouton A](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_a.png) | Utiliser/Parler |
| ![Bouton Y](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_y.png) | Prendre/Déposer |
| ![Bouton X](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_x.png) | Inventaire |
| ![Bouton Select](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_select.png) | Clavier virtuel |
| ![Bouton Start](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_start.png) | Menu du jeu |
| ![Gachette gauche](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_l.png) | Passer la cinématique |
| ![Gachette droite](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_r.png) | Courir |
| ![R3](https://github.com/lmerckx/recalbox-os/blob/master/wiki/images/controller/button_r3.png) | Passer le dialogue/Tourner la tête |