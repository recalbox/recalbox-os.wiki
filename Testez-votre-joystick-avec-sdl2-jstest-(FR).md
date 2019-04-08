Avec la version recalbox 4.1, nous utilisons SDL2 pour la configuration des manettes.  
   
Pour tester votre manette vous devez ouvrir une session ssh via putty.   
puis   
executer la commmande suivante : `sdl2-jstest`


### Lister le numéro de vos pad avec la commande suivante : 
```
sdl2-jstest --list
```

Résultat : 
```
```

### Test votre pad avec la commande suivante : 
```
sdl2-jstest -e 0
```
où 0 est le numéro de votre manette détectée avec la commande sdl2-jstest --list

Exemple avec une manette N64 en cliquant [ici](https://forum.recalbox.com/topic/9016/a-lire-manettes-n64)