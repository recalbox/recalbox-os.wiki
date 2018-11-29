Afin d'obtenir un terminal avec un accès root sur la recalbox, vous avez deux options:

- **SSH**
Se connecter via ssh à la recalbox, avec les informations d'identification suivantes: nom d'hôte (recalbox) ou ip, "root" comme login et "recalboxroot" comme mot de passe. Vous pouvez utiliser un terminal à partir d'un Mac, [MobaXterm](http://mobaxterm.mobatek.net/) or [Putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/) sur Windows, ou un Shell sous linux.  
Tapez : `ssh root@the_recalbox_ip`   

> Sous Mac si vous obtenez cette erreur : `Error opening terminal: xterm-256color`, dans les préférences Terminal onglet "Profils" puis "Avancé" changer “x-term 256 colors” en “x-term”.
>
> Si cette erreur se présente en voulant utiliser _nano_ dans l'invite de commande de la recolbox taper au préalable `TERM=xterm`
   

- **Accès direct**
Sur l'interface emulationstation, appuyez sur F4 pour quitter, puis sur Alt + F2 pour obtenir un terminal et utilisez les mêmes identifiants que ci-dessus.

