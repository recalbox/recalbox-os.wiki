### **Challenge/Succès avec retroarch :**

Le site internet [retroachievements.org](http://www.retroachievements.org) propose des challenges/succès/trophées sur les tels NES, SNES, GB, GBC, GBA, Megadrive/Genenis, PCengine, prochainement FBA libretro, N64, GameGear

### **Création d'un compte** :  
Vous devez [créer un compte](http://retroachievements.org/createaccount.php) sur le site [retroachievements.org](http://www.retroachievements.org).

Noter votre pseudonyme (Username) et votre mot de passe (password) dans un coin car ils vont servir à configurer retroachivements dans retroarch.

### **Activation du compte dans Emulationstation sous recalboxOS ** 

Brancher votre clavier   
Ouvrir le menu d'emulationstation (bouton start)

Aller dans   

`Options Jeux> Options de Retroachievements`   

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/menu_es_retroachievements1.png)

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/menu_es_retroachievements2.png)   

`Retroachievements > ON`   
`Nom Utilisateur > mettre votre pseudonyme`    
`Mot de passe > votre mot de passe`  

### **Activation du compte manuellement sous recalboxOS** 

### **Editer le fichier recalbox.conf**

via ssh avec putty et le commande nano

`nano /recalbox/share/system/recalbox.conf`  
ou  
[winscp avec l'éditeur Notepad++](https://github.com/recalbox/recalbox-os/wiki/acces-via-WinSCP-%28FR%29)  

Ajout ses 3 lignes en remplaçant pseudonyme et motdepasse par ceux créer lors de votre inscription.  
```
## Enable retroarchievements (0,1)
## Set your www.retroachievements.org username/password
## Escape your special chars (# ; $) with a backslash : $ => \$
global.retroachievements=1
global.retroachievements.hardcore=0
global.retroachievements.username=
global.retroachievements.password=
```   
   
Le mode hardcore désactive les fonctions de rewind, crédit illimité etc...  
   

Sauvegarder votre recalbox.conf, rebooter votre recalbox.  


### **Configuration des émulateurs/core compatible avec retroachievements.**

Tous les cores libretro ne sont pas compatibles avec retroachievements. 

Voici la liste des emulateurs/core qui fonctionnent avec retroarch/retoachievements

Afficher le menu d'emulationstation ( bouton start)

Options jeux > advanced >  
* NES > EMULATEUR LIBRETRO > CORES QUICKNES / FCEUMM  
* SNES > EMULATEUR LIBRETRO > CORE SNES9X_NEXT  
* GB/GBC/GBA > DEFAULT 
* MEGADRIVE > DEFAULT (picodrive) 
* PCENGINE >DEFAULT (pour le moment ce n'est pas supporté par le core libretro)
* FBA Libtreto / Neogeo FBA Libretro > DEFAULT (soon vers 2018.x.x)
* GameGear > Genesis (Default) (soon vers 2018.x.x)
* N64 > Emulateur (Libretro) , Glupen64 (core)(soon vers 2018.x.x)

Voici à quoi peut ressembler votre page sur retroachievements, où vous trouvez les challenges à obtenir.

![](https://image.noelshack.com/fichiers/2018/23/7/1528622832-01.png)

Pour visionner les challenges/trophées dans retroach , il suffit d'activer le menu retroarch (hotkey+B)  
Quick Menu > Achievements list

La liste des jeux compatibles sont disponibles sur [cette page](http://retroachievements.org/gameList.php)   
   
### **Quelles roms sont compatibles ? **   
   
En général les roms USA fonctionnent mieux pour les retroachievements à quelques rares exceptions on peut avoir aussi quelques roms européennes.   
Vous pouvez trouver une liste de roms avec leurs HASHES (MD5) autrement dit leur signature numérique en vous rendant sur la page du jeu et en cliquant sur le lien  à droite HASHES LINKED TO THIS GAME.     
Vous verrez une liste de signatures de roms compatible avec les retroachievements.   

![](https://image.noelshack.com/fichiers/2018/23/7/1528623382-02.png)   
   