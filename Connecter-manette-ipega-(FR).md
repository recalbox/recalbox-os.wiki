### Astuces pour les manettes IPEGA

Connecter votre recalbox au réseau puis via putty,

- Trouver la référence de votre manette via la commande evtest par exemple
```
PG-9055
```
- saisir ses différentes commandes en validant par la touche Enter

```
mount -o remount, rw /
echo 'SUBSYSTEM=="input", ATTRS{name}=="PG-9055", MODE="0666", ENV{ID_INPUT_JOYSTICK}="1"'>>/etc/udev/rules.d/99-joysticks-exotics.rules
reboot && logout
```
### Connexion en bluetooth :   
    
-Faire un reset de votre manette IPEGA si vous l'utilisez avec un autre périphérique.
- Mettre le mode Home+X
- Executer la recherche de manette bluetooth dans le menu Emulationstation > Options Manettes