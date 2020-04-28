# Prototype
Afin de préparer le projet et de se donner une idée des grosses problématiques à résoudre, un prototype a été conçu par Raphaël. Ce projet était sur le principe de l'écran 8x8 du Sense Hat qui a dû être substitué à cause de l'impossibilité de brancher plus de Hat dessus, a beaucoup moins de fonctionnalités que la version actuelle, puisqu'elle ne propose qu'une option lancer et une option configurer, avec seulement dans la configuration la possibilité de régler le nombre de vies, le temps disponible, le bonus de temps à chaque module désamorcé et la difficulté sans compter le fait que le jeu ne se réinitialisait pas pour nous renvoyer sur le menu principal, softlockant donc le jeu et forçant le joueur à redémarrer pour relancer une partie. De plus, le visuel de ce module est beaucoup moins bien que celui de la version actuelle, puisque les symboles étaient remplacés par des chiffres dans un menu, retirant une partie du gameplay, et toutes les cases ne sont pas de la même taille, en plus de l'écran 8x8 qui, au final, était assez difficile à lire. Enfin, du coté du fonctionnement, le prototype était toujours dans l'idée de séparer le script en plusieurs parties afin de gagner en lisibilité, mais la différence étant que cette séparation n'est qu'entre deux fichiers, l'un contenant le moteur du jeu, l'autre le code des modules.

Le prototype nous a tout de même aidé à poser des bases sur notre projet, mais il montre surtout une évolution d'entre le début et la fin du projet, en particulier au niveau des fonctionnalités qui se sont démultiplié rien que dans le menu principal, et le design des modules qui ont grandement évolué, comme le montre l'écran, beaucoup plus lisibles, le coffre-fort avec l'émulation d'une roulette, le simon avec des cases carrées et centrées, le morse avec sa fenêtre secondaire avec les symboles affichés, donnant un air plus travaillé et plus beau au jeu. De plus, on peut noter la structure du code qui, cette fois, exécute la totalité du code dans un dossier, rendant le code dans un premier lieu beaucoup plus facile à lire, puisqu'il suffit de n'ouvrir que le code du module que l'on veut examiner, et permettant ainsi de créer facilement des mods, ce principe étant le but de la problématique lui-même.

***

Voici quelque images de ce prototype :


Jeu sur le menu principal, l'option "lancer" est sélectionnée (texte défilant) : 

![image](https://user-images.githubusercontent.com/22552131/80536426-ab4ed900-89a2-11ea-8866-4d34642d9e24.png)

Jeu sur le menu principal, l'option "configuration" est sélectionnée (texte défilant) : 

![image](https://user-images.githubusercontent.com/22552131/80536608-e94bfd00-89a2-11ea-8007-abffaccc0156.png)

Jeu sur le menu principal, menu des cartes pour le morse ouvert : 

![image](https://user-images.githubusercontent.com/22552131/80536736-1d272280-89a3-11ea-9fe0-809c1cefc970.png)

Jeu indiquant que le temps est passé sous un seuil critique, les boutons sont allumés : 

![image](https://user-images.githubusercontent.com/22552131/80536827-4a73d080-89a3-11ea-867b-2bda89b5acbd.png)