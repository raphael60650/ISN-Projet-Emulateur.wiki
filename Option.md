# Option de la bombe
La bombe peut être configurée depuis le menu principal pour ajuster certains paramètres.
## Menu Principal
Dans le menu principal, il y a pour l'instant 7 options :
- #### Lancer
Permet de débuter une partie classique. Le but consiste en désactiver tous les modules pour désamorcer la bombe.

- #### Mode Infini
Permet de lancer le mode infini : les modules se réactivent tous après avoir été désamorcé, vos vies se réinitialisent, mais le temps restant se conserve.

- #### Option
Permet d'accéder à un sous-menu permettant de changer certaines valeurs pour les paramètres.
Voir _Sous-Menu Option_ plus bas

- #### Historique
Permet d'accéder à un sous-menu contenant la liste des dernières parties que vous avez jouée, avec leurs statistiques tels que : leur seed, le mode de jeu utilisé (Classique / Infini), si elle a été gagnée ou perdu, sa durée, le nombre de module ayant été désamorcé, le nombre de module désamorcé par minute, les paramètres utilisés lors de la partie, si cette partie a été archivée afin d'éviter la suppression automatique (Voir _Maximum Score Sauvegardé_ dans _Sous-Menu Option_) et enfin une option pour la supprimer.

Note : faire droite en sélectionnant la statistique `seed` lancera une partie avec la même seed et le même mode de jeu que lorsque la partie original a été lancée (la partie devrait donc être identique). Cependant, si un module a été fortement mise à jour dans sa mécanique, qu'un module ait été supprimé ou ajouté ou que les paramètres ne sont plus les mêmes, il est possible que la partie ne soit pas identique.

- #### Statistique
Permet d'accéder à un sous-menu contenant une liste de vos statistiques de jeu tels que : le nombre de module que vous avez désamorcé au total, le temps de jeu total, votre nombre moyen de nombre de module désamorcé par minute, le nombre total de partie classique jouée, le nombre total de partie infini jouée, le nombre total de partie jouée, le nombre de partie classique gagnée (avec pourcentage) et le nombre de partie classique perdu (avec pourcentage).

- #### Réinitialiser les options
Permet de remettre les valeurs des paramètres aux valeurs par défaut.

- #### Quitter
Ferme l'application.

## Sous-Menu Option
- #### Difficulté
Permet de changer la difficulté entre Facile, Normal et Difficile. Rend les modules plus ou moins difficiles à désactiver en changeant les conditions pour les désamorcer. (défaut: Normal)

- #### Vie
Permet de changer le nombre d'erreur maximum que le démineur est autorisé à faire. Varie entre 1 et 10 (défaut: 3)

- #### Temps
Permet de changer le temps (en seconde) que le joueur a à sa disposition pour désamorcer la bombe. Varie entre 30s et 600s (défaut: 180s)

- #### Bonus de temps
Permet de changer le temps rajouté au joueur lorsqu'il arrive à désamorcer un module complètement. Varie entre 0s et 180s (défaut: 30s)

- #### Malus de temps
Permet de changer le temps retiré au joueur lorsqu'il perd une vie en se trompant. Varie entre 0s et 60s. (défaut: 0s)

- #### Module négligeable
Permet de négliger le désamorçage d'un module. Par exemple, si cette valeur est défini à 2 et qu'il y a 5 modules à désactiver, alors il n'est nécessaire de n'en désamorcer que 3. Varie entre 0 et 10 (défaut: 0)

- #### Mode daltonien
Permet de changer la couleur des boutons du simon afin d'être plus facile à distinguer lorsqu'il clignote pour un daltonien.

Aucun (par défaut): Aucune modification sur les couleurs

Protanopie : Le rouge est remplacé par du gris et du noir.

Deutéranopie : Le rouge est remplacé par du gris et du noir.

Tritanopie : Le bleu est remplacé par du gris et du noir.

- #### Maximum score sauvegardé
Permet de choisir combien de parties sont sauvegardées au maximum dans l'historique. Varie entre 5 et 300 (défaut: 30)