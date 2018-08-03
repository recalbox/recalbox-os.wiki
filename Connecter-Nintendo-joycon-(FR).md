### Connecter Nintendo Joycon avec Recalbox   
   
![](https://images-na.ssl-images-amazon.com/images/I/81HcDCFUQFL._SL1500_.jpg)

Attention cette technique prend en charge chaque joycon comme deux manettes indépendantes, pas de possibilité de réunir les joycon en une seule manette.

- Détacher les joycons de la nintendo Switch, puis appuyer sur le petit bouton noir situer entre les boutons L et R.

Cette opération sera à renouveler lorsque la manette s’éteint.

- Trouver l'adresse Mac de votre manette :

Via putty en ligne de commande, saisir cette commande en validant par ```enter```.

```
bluetoothctl
```

- Votre manette est reconnue sous la forme :

```
-[NEW] Device AA:88:EB:D2:59:34 Joy-Con (R)
```

Notez l'adresse MAC de votre manette ! !

- Puis saisir les commandes suivantes l'une après l'autre :

```
agent on
default-agent
power on
scan on
```
- Attendez que bluetoothctl affiche votre appareil, puis taper ces commandes :
```
pair AA:88:EB:D2:59:34
connect AA:88:EB:D2:59:34
trust AA:88:EB:D2:59:34
```
- Si ces commandes retournent ```successfull```, alors votre joycon est connecté à votre recalbox.
Rendez-vous dans l'option des manettes pour configurer les touches dans le menu d'Emulationstation.