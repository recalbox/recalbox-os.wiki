Pour vérifier la signature d'un fichier autrement dit son MD5 checksum.   

###Sous Windows :     
    

Téléchargez <a href="http://www.winmd5.com/download/winmd5free.zip">winmd5free</a>
Installez-le puis   
cliquer sur le bouton browse pour sélectionner votre fichier   
Entrer le checksum recommandé sur cette page (<a href="https://github.com/digitalLumberjack/recalbox-os/wiki/Ajoutez-des-bios-%28FR%29">Voir ajouter des bios</a>) en le mettant dans la zone Original file MD5 puis cliquer sur Verify   


EXEMPLE :  **gba_bios.bin**   
   
<a href="http://www.zimagez.com/zimage/winmd5freev1200.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/winmd5freev1200.png" alt="Visionner l'image" /></a>   

**Méthode alternative :**

Depuis Powershell v4.0 (Windows 8.1 et supérieur), la commande get-filehash permet de vérifier nativement le checksum d'un fichier.
1. Lancer powershell.exe
2. Exécuter la commande : Get-FileHash "fichier à vérifier" -Algorithm MD5

Tips : pour tester tous les fichiers d'un dossier (de manière récursive), exécutez la commande "Get-ChildItem -recurse | % {Get-FileHash $_.Fullname -Algorithm MD5} | select Path,Hash | ft -AutoSize" après s'être positionné dans le répertoire.


**Méthode alternative 2 :**   
    
Vous pouvez aussi télécharger ce script : [HackCheck Shell Extension](http://code.kliu.org/hashcheck/ )
Qui permet d'ajouter un onglet supplémentaire dans les propriétés d'un fichier pour windows 10.   

![](https://image.noelshack.com/fichiers/2019/32/7/1565533482-01.png)
    


### Linux / MacOSX : 
Utilisez la commande `md5sum`.
Dans terminal, pour vérifier le checksum des fichiers bios, utilisez la commande shasum suivie du nom du fichier.