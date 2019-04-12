## Branches
Les branches git de recalbox-buildroot sont créées de la manière suivante:
- la branche **unstable** pour une version est la version la plus récente identifiée: _rb-4.0.X_. Le nouveau code est poussé sur cette branche.
- lorsqu’une version majeure doit être faite (** 4.0.0 **), une nouvelle branche est créée (_rb-4.1.X_) et la branche _rb-4.0.X_ est stabilisée (toutes les versions de packages buildroot sont verrouillées sur un commit ou branche).
- pour une version mineure d'une branche stabilisée, la libération et les balises seront suffisantes.

## Constructions et versions
- les builds **_unstable_** sont créés chaque nuit sur la branche _unstable_ actuelle.
- Les images **_beta_** sont créées avec le dernier _unstable_ qui a été testé et fonctionne.
- les images **_stable_** sont créées avec l'image d'un _beta_ candidat à une version stable.

## Mises à jour de Recalbox
Le recalboxOS peut être configuré pour effectuer ses mises à jour à partir de l'un des trois niveaux suivants:
Le recalbox.conf `updates.type` peut être défini sur` stable`, `beta` ou` unstable`.

## Archive Recalbox
La http://archive.recalbox.com/4/ contient les fichiers suivants:

- rpi1 /
    - stable /
        - last -> le lien vers la dernière version stable de rpi1
    - beta /
        - last -> le lien vers la dernière version beta
    - instable /
        - last -> le lien vers la dernière version instable
        - recalbox-unstable-4.1.X-20150217 /
        - recalbox-unstable-4.1.X-20150210 /
        - recalbox-unstable-4.1.X-20150201 /
- rpi2 /
    - stable /
        - last -> le lien vers la dernière version stable de rpi2
    - beta /
        - last -> le lien vers la dernière version beta
    - instable /
        - last -> le lien vers la dernière version instable
        - recalbox-unstable-4.1.X-20150217 /
        - recalbox-unstable-4.1.X-20150210 /
        - recalbox-unstable-4.1.X-20150201 /

Le `system.updates.version` définira le chemin du répertoire à rechercher. Ensuite, le fichier `recalbox.version` de chaque répertoire de publication sera comparé au fichier local` recalbox.version`