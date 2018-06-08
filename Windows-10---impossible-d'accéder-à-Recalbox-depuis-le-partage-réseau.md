## Cas n°1: Aucun ordinateur, incluant Recalbox, n'est visible depuis Windows

Si vous ne voyez aucun ordinateur depuis le réseau de Windows 10, c'est parce que la découverte du réseau est désactivée par défaut et que la configuration du réseau est positionnée sur "publique" ou que "rendre ce PC détectable" est sur "désactivé".

Vous devez aller dans les paramètres réseau et mettre votre réseau en mode "privé", ou mettre "rendre ce PC détectable" sur activé".

[Un petit tutoriel en images ici.](https://forum.recalbox.com/topic/10621/mini-tuto-windows-10-que-faire-si-recalbox-n-est-pas-accessible-en-r%C3%A9seau)

## Cas n°2: Recalbox n'est plus accessible depuis la mise à jour n°1709 de Windows 10

Depuis cette mise à jour, vous voyez Recalbox dans votre réseau, mais vous ne pouvez plus y accéder.

Explication officielle (en anglais): https://tech.nicolonsky.ch/windows-10-1709-cannot-access-smb2-share-guest-access/ ou https://support.microsoft.com/fr-fr/help/4046019/guest-access-smb2-disabled-by-default-in-windows-10-server-2016

Réparation rapide: Téléchargez et appliquez [ce patch](https://mega.nz/#!rUA3xDgI!a14w9TqQWinLriLANpk7BF_WkoNg8mw6fHloyPEZMPg)

Ce patch va désactiver la sécurité sur les accès réseaux anonymes dans Windows pour rétablir l'accès à Recalbox.

## Cas n° 3

Aller dans tous les paramètres / applications / programmes et fonctionnalités / activer ou désactiver des fonctionnalités windows et cocher : support de partage de fichiers SMB 1.0/CIFS / client SMB1.0/CIFS... puis redémarrer Windows.