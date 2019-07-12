

Tout d'abord, pour ce tutorial, j'ai répris des éléments de la notice fournie avec le monnayeur exclusif suivant :

http://www.smallcab.net/monnayeur-comparatif-facade-p-902.html

version Amazon 👍

https://www.amazon.fr/gp/product/B018VEURLS/ref=oh_aui_detailpage_o02_s00?ie=UTF8&psc=1

Aussi, sachez qu'en aucun cas je ne fais de publicité pour les enseignes ci dessus, ce ne sont juste que des exemples.

Enfin je ne saurai être tenu responsable en cas de problème.

1 - Principe de fonctionnement du monnayeur

Le monnayeur comparateur fonctionne par comparaison entre la pièce insérée et la pièce dite « témoin » installée en permanence dans le monnayeur. Le monnayeur analyse la signature électronique de la pièce insérée et la compare avec la signature électronique de la pièce témoin. Si la pièce insérée a une signature proche de la pièce témoin, la pièce est acceptée→ sinon la pièce est refusée.→ Lorsqu'une pièce est acceptée, le monnayeur génère une impulsion électrique à destination du Raspberry pi.

Cette impulsion est reconnue par Recalbox (Touche Select) et un crédit de jeu est alors octroyé au joueur.

Note : il est possible d'utiliser des jetons métalliques (« token ») à la place des pièces.

Très simple à base de quatre fils:

. Rouge: +12V à brancher sur une alimentation 12V/1A.

https://www.amazon.fr/noir-s%C3%A9curit%C3%A9-CCTV-alimentation-cam%C3%A9ra/dp/B00B0T5D5W/ref=sr_1_1?ie=UTF8&qid=1481099754&sr=8-1&keywords=Alimentation+12V%2F1A)

. Blanc: Insert coin à brancher sur le gpio (ou controlleur USB), correspondant à la touche "Select" sous recalbox. /!\ Obligatoirement par l'intermédiaire d'un "relais"/!\

. Noir: Masse à brancher sur le 0V de l'alimentation 12V/1A.

. 2 Gris: Compteur (non utilisés ici)

2 - Installation avec un Raspberry Pi

Vous l'aurez compris, l'utilisation de "CE" monnayeur avec un Raspberry Pi nécessite obligatoirement l'utilisation d'un composant électronique intermédiaire appelé « relais » ou « hack clavier » pour les puristes.

Voici donc une solution à moindre frais pour fabriquer vous même ce "hack clavier"

3 - Liste du matériel à prévoir

    1 bon fer à souder, du fil pour faire les pistes, de l'étain et de l'huile de coude

    1 Relais 12V (5 fils)

https://www.amazon.fr/%C3%A9lectromagn%C3%A9tique-montage-Electrom%C3%A9nager-contr%C3%B4le-BI084/dp/B013SPRXQC/ref=sr_1_13?ie=UTF8&qid=1481098401&sr=8-13&keywords=relais+12V

    1 Carte Prototype

https://www.amazon.fr/Pixnor-platine-Prototype-soudure-Circuit/dp/B01GUZ5L6G/ref=sr_1_6?ie=UTF8&qid=1481098476&sr=8-6&keywords=carte+pcb

    2 borniers

https://www.amazon.fr/SODIAL-poles-distance-Bornier-250V/dp/B00I00OHHY/ref=pd_sim_107_1?_encoding=UTF8&psc=1&refRID=NWQN6HYVB76TBMW7RVFP

4 - Schéma de montage du "hack clavier"

Hack Clavier

5 - Câblage

/!\N'hésitez surtout pas à tester votre carte AVANT de la raccorder à votre raspberry et monnayeur/!\

Le câblage du monnayeur avec un Raspberry Pi nécessite donc l' installation de ce "hack clavier" ENTRE le monnayeur ET le GPIO de votre Raspberry pi.

Les 2 broches du « Bornier 1 » sont à connecter :

• l'une sur le fil "0V" de votre alimentation 12V/1A.

• l'autre sur le fil "blanc" de votre monnayeur.

Les 2 broches du « bornier 2 » sont à connecter :

• l'une sur la pin « GND » du connecteur GPIO du Raspberry Pi.

• l'autre sur une pin « GPIOxx » du connecteur GPIO du Raspberry Pi. (touche Select)

/!\ Il existe plusieurs modèles / générations de Raspberry Pi /!\

Se reporter à la documentation spécifique à votre modèle pour bien identifier le connecteur GPIO du Raspberry Pi et la position des broches « GND » et « GPIOxx » au sein de ce connecteur :

• https://fr.wikipedia.org/wiki/Raspberry_Pi

• https://www.raspberrypi.org/

![](https://camo.githubusercontent.com/b4299dac8916e5144f08c9714d9ebac016e81a38/68747470733a2f2f73332d65752d776573742d312e616d617a6f6e6177732e636f6d2f666f72756d732e726563616c626f782e636f6d2f33643837316434632d663734322d346266372d393366632d3062383035613439666365312e6a7067)