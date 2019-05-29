## Le problème

Lorsque Kodi est mode démarrage automatique sur recalbox, il est possible sur certain système, le service réseau ne soit encore démarré lorsque celui-ci se lance. Cela cause des problèmes pour les utilisateurs qui possèdent des partages réseaux ou utilise une Base de données distante.

## Solution de contournement pour les versions pré 4.X.X

Si vous utilisez une version inférieur au version 4.X.X, la solution la plus simple est de quitter puis relancer kodi depuis emulestation, le réseau devrait avoir eu le temps durant l'intervalle de démarrer.

## Sur Recalbox 4.x (et versions ultérieures)

Dans le fichier recalbox.conf, chercher dans la section A - System options :

    ;kodi.network.waitmode=required
    ;kodi.network.waittime=10
    ;kodi.network.waithost=192.168.0.50

Décommenter les lignes et modifier les valeurs selon vos besoins en supprimant le point virgule.

_kodi.network.waitmode_
* **required** - Utiliser cette option afin de forcer kodi à ne pas pouvoir se lancer avant d'avoir pu joindre l'adresse ip indiquée.
* **wish** - Utilise un compte à rebours plutot que l'option de devoir pinger une machine avant de démarrer.

_kodi.network.waittime_
* Temps en seconde à attendre avant que le démarrage de kodi échoue (lorsque "required" est renseigné) ou continue son démarrage (lorsque wish est renseigné)

_kodi.network.waithost_
* L'adresse Ip du système utilisée pour tester la connexion réseau (exemple : l'adresse ip de votre box ou de votre partage réseau utilisé par kodi)