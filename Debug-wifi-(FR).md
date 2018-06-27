Comment se connecter en wifi ?

# Pré-requis 

* Vérifier que votre dongle wifi fait parti de la [[liste de compatibilité|Compatibility (EN)]] ou que vous possédez un RPI3
* Vérifier que votre clé wifi soit en WPA2, ne contienne pas de caractères spéciaux de préférence sinon voir plus bas   
* Vérifier que votre wifi est en mode découverte
* Si votre point d'accès utilise le cannal 12 ou 13, ~~passer sur un canal inférieur ou [mettre à jour le firmware](https://raspberrypi.stackexchange.com/a/43616)~~ ==> Voir [[Wifi country code|Wifi country code (EN)]]
* [[Blacklister le wifi intégré|blacklist wifi rpi3 (FR)]] si vous souhaitez utiliser une clé wifi USB

# Configuration via emulationstation   

Brancher un clavier   
Se rendre dans le menu d'emulationstation (Start)     
Options Réseau > Wifi sur On et entrer les informations SSID, Clé    
Redémarrer recalbox.   


# Configuration [[via recalbox.conf|recalbox.conf (FR)]]

* Connecter recalbox via le câble réseau en rj45
* Modifier le fichier recalbox.conf via winscp et notepad++ ou putty en utilisant la commande nano pour l'édition
* Activer le wifi 
* Supprimer les points virgules devant les deux lignes
* Enregistrer , fermer la session et redémarrer recalbox.

```
## Activate wifi (0,1)   
wifi.enabled=1   
## Wifi SSID (string)  
wifi.ssid=new ssid   
## Wifi KEY (string)   
wifi.key=new key   
```  
    
Si caractères spéciaux dans la clé wifi :   
Prenons par exemple 1a4a&9f5g8!41d   
il faut rajouter des anti-slash devant ces caractères dans le fichier recalbox.conf :
   
```
## Wifi KEY (string)   
wifi.key=1a4a\&9f5g8\!41d   
```   

### Dans recalbox directement   
        
Si vous n'avez pas la possibilité de connecter un câble réseau
Brancher un clavier   
Il faut sortir d emulationstation avec les touches suivantes: 

F4 suivi de alt+F2   
   
```
user : root      
mdp : recalboxroot     
```
   
puis éditer recalbox.conf avec la commande nano :

```
nano /recalbox/share/system/recalbox.conf
```

Enregistrer les modifications `cltr+x`  puis `Y` et redémarrer (reboot).

# Dépannage

## Cas n°1: panne systématique

Si votre Recalbox ne se connecte pas du tout à votre routeur wifi ou votre box, voici les points importants à contrôler:
1. Vérifier qu'aucun câble ethernet n'est branché sur Recalbox. En effet, cela désactive automatiquement le wifi.
2. Vérifier que le canal wifi du routeur ou de la box est bien inférieur à 12, notre système car notre système utilise actuellement un protocole américain qui ne gère pas les canaux 12 et 13.
3. Vérifier que le le protocole wifi est bien le WPA et non le WEP.

## Cas n°2: panne aléatoire ou après (re)démarrage

Si votre Recalbox parvient bien à se connecter au wifi après paramétrage, mais que vous rencontrez des difficultés lorsque vous l'éteignez et la rallumez, surtout depuis la mise à jour du 09/02/2018, notez qu'il est **impératif** d'éteindre correctement votre Recalbox. Cela signifie que vous devez passer par le menu d'Emulationstation pour arrêter le système avant de couper l'alimentation.

Pour rappel, comme pour tout ordinateur, le fait de couper l'alimentation sans éteindre proprement Recalbox risque de corrompre les données.

En ce qui concerne le wifi, nous avons fait une mise à jour permettant le montage réseau via wifi, et Recalbox a maintenant besoin de sauvegarder les informations wifi à l'extinction. C'est pourquoi il est capital de l'éteindre correctement.


Si aucune de ses astuces ne fonctionnent ou que votre dongle wifi ne fait pas parti de la liste de compatibilité   
merci de poster un [dmesg complet](https://github.com/recalbox/recalbox-os/wiki/D%C3%A9pannage-dmesg-output--%28FR%29) sur le forum en donnant les informations sur le modèle de votre dongle.
