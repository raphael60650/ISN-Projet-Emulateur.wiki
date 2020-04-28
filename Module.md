# Les modules
Le jeu consiste en désamorcer plusieurs modules avant que le compte à rebours atteigne 0 ou que le joueur perde toutes ses vie. Cette page sert à se renseigner un peu sur chacun des modules prédéfinis et surtout, pour les bidouilleurs, de connaître les dépendances de ces modules, car oui, certains sont nécessaires aux fonctionnements d'autres module, voire même à celui du moteur du jeu lui-même !
***
## Ecran d'affichage
L'écran est le module permettant d'afficher du texte pour communiquer avec le joueur. Il est utilisé pour naviguer dans le menu et afficher le compte à rebours avant détonation, ainsi que de prévenir lors du désamorçage d'un module, ou au contraire lors d'une erreur.

* Une fonction `write` permet d'afficher un message dessus, sous la forme `classModule["display"].write("message")`
* Il est affiché dans la case `row = 1, column = 1`
* Le jeu est dépendant de ce module puisque le moteur l'utilise pour le menu et le chronomètre, il ne doit pas être supprimé du dossier module.

***
## Fils
Le module des fils consiste en 6 LEDs et 6 fils qui doivent être coupés en fonction de leur état : elles peuvent clignoter, rester allumées ou être éteintes. Au démarrage d'une partie, le statut de ces 6 LEDs est choisi aléatoirement entre les 3 possibilités.

* La class contient une variable `dico_wire`, contenant les objets tkinter des textes, des LEDs et des fils, mais surtout de l'état de la LED et si le fil est coupé ou non. Cela s'obtient de la manière suivante : `classModule["wire"].dico_wire["identifiant de la LED"]["LIT"]` pour l'état de la LED, et `classModule["wire"].dico_wire["identifiant de la LED"]["CUT"]` pour l'état du fil. Par exemple, l'état de la LED C s'obtient avec : ``classModule["wire"].dico_wire["C"]["LIT"]``
* Ce module est affiché en `row = 1, column = 2`
* Il est dépendant du module simon et du module bouton, qui utilise tous les deux l'état des LEDs pour leur règle de jeu.

***
## Coffre-fort
Le coffre-fort est un module contenant une LED, un potentiomètre et un bouton. Le but est, en navigant parmi 4 plages de valeurs avec le potentiomètre, d'appuyer sur l'une d'entre elles en fonction de l'état de la LED.

* Le potentiomètre correspond à la variable classModule["safe"].scale
* Ce module est affiché en `row = 1, column = 3`
* Aucune dépendance.

***
## Simon
Le simon est un module contenant 4 boutons, et tout comme sur un super simon classique, le but est de répéter la séquence donnée par le jeu, à la différence que les boutons sur lesquels appuyez sont réattribué à d'autre boutons que celui qui s'allume.

* Il contient la fonction `classModule["simon"].bind(UpCmd, DownCmd, LeftCmd, RightCmd)` permettant d'associer une commande à chacun des boutons.
* Ce module est affiché en `row = 2, column = 1`
* Le jeu est dépendant de ce module puisqu'il permet de naviguer dans le menu principal, et il est dépendant du module des fils, car les LEDs de ce module définissent comment désamorcer le module.

***
## Morse
Le morse consiste en une LED et un lecteur NFC, ainsi que 12 cartes. Le but est, en fonction d'un mot en morse émis par la LED, de déterminer laquelle des cartes doit être scannée avec le lecteur afin de désamorcer.

* Il contient la sous-fenêtre classModule["morse"].SelectFen où sont affichés les symboles.
* Ce module est affiché en `row = 2, column = 2`
* Aucune dépendance.

***
## Bouton
Ce module consiste en un simple bouton qui doit être appuyé après avoir désamorcé tous les autres modules.

* Aucun objet intéressant contenu.
* Ce module est affiché en `row = 2, column = 3`
* Dépendant du module des fils, puisque des règles peuvent varier en fonction des LEDs de ce module.