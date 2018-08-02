### Connecter Nintendo Joycon avec Recalbox   
   
- Réunir les deux joycons de la nintendo Switch.   
- Via putty en ligne de commande saisir les commandes suivantes en validant par enter. 
 Trouver l'adresse Mac de votre manette : 
```
hcitool scan
```
puis saisir les commandes suivantes :  
```
bluetoothctl
agent on
default-agent
power on
scan on
```
Attendez que bluetoothctl affiche votre appareil    
AA:BB:CC:DD:EE:FF est l'adresse Mac de votre manette.
```
pair AA:BB:CC:DD:EE:FF
connect AA:BB:CC:DD:EE:FF
trust AA:BB:CC:DD:EE:FF
```
   