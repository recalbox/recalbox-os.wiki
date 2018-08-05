### Astuces pour les manettes IPEGA

Connecter votre recalbox au réseau puis via putty,

- Trouver la référence de votre manette via la commande evtest par exemple
```
PG-9055
```
   
- Adapter ` ATTRS{name}=="PG-9055"` en fonction de la référence de votre manette, et copie/coller l'ensemble de ces commandes dans la fenêtre de Putty et valider par la touche enter.   
   

```
mount -o remount, rw /
echo 'SUBSYSTEM=="input", ATTRS{name}=="PG-9055", MODE="0666", ENV{ID_INPUT_JOYSTICK}="1"'>>/etc/udev/rules.d/99-joysticks-exotics.rules
reboot && logout
```
### Connexion en bluetooth :   
    
- Faire un reset de votre manette IPEGA si vous l'utilisez avec un autre périphérique.
- Mettre le mode Home+X
- Executer la recherche de manette bluetooth dans le menu Emulationstation > Options Manettes  
   
Vous pouvez vérifier si votre ipega est déjà dans la liste de ce fichier  : 
`/etc/udev/rules.d/99-joysticks-exotics.rules`   

Si ce n'est pas le cas, merci d'ouvrir une issue pour qu'elle soit ajouté à la prochaine mise à jour de recalbox.
https://gitlab.com/recalbox/recalbox/issues