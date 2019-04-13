piFBA, libretro_fba, mame 2003, mame 2003-plus, mame 2010 et iMame4all acceptent tous des versions de roms différentes.
Pour savoir si vos roms sont compatibles, vous pouvez utiliser clrmamepro.

Ce logiciel va utiliser un fichier .dat qui contient les informations des roms pour une version donnée, et va vérifier si vos roms correspondent. Il utilise crc sur tous les fichiers dans des archives .zip, et vous dira quels sont les fichiers manquants ou ne correspondants pas.

Premièrement récupérez le fichier .dat correspondant à l'émulateur que vous souhaitez utiliser :

- piFBA : https://raw.githubusercontent.com/digitalLumberjack/recalbox-os/master/wiki/dat/fba_029671_od_release_10_working_roms.dat
- iMame4All : https://github.com/libretro/mame2000-libretro/blob/master/metadata/MAME%200.37b5%20XML.dat   
- Fba 0.2.97.44 : https://github.com/libretro/fbalpha/blob/master/dats/FB%20Alpha%20(ClrMame%20Pro%20XML%2C%20Arcade%20only).dat  
- Mame 2003 : https://github.com/libretro/mame2003-libretro/blob/master/metadata/mame2003.xml   
- Mame 2003-plus : https://github.com/libretro/mame2003-plus-libretro/blob/master/metadata/mame2003-plus.xml     
- Mame 2010 : https://github.com/libretro/mame2010-libretro/blob/master/metadata/mame2010.xml   
  

Télécharger ClrmamePro : 
Utilisateur windows : http://mamedev.emulab.it/clrmamepro/ (fonctionne dans wine pour les utilisateurs linux)   
Utilisateur MacOS X : http://www.emulab.it/, une version en beta est disponible.   
    
Chargez votre fichier .dat dans la section « **Profiler** ».

Allez dans **Settings** et définissez le « rom path » vers votre répertoire contenant vos roms.

Finalement, utilisez le **Scanner** pour scanner votre répertoires de roms, et vérifiez les logs pour voir quels sont les fichiers manquants.   
    