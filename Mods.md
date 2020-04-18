# Mods
Un mod est une modification communautaire d'un jeu afin d'y ajouter un contenu. Cela permet aux joueurs de pouvoir ajouter leur concept à un jeu qu'il apprécie. Même si le projet n'est pas destinée à devenir un AAA et que ce n'est qu'un projet d'informatique, nous avons pensé cela important d'avoir un programme simple pour un joueur à moduler à sa guise. Voici alors comment installer ou créer un mod: 

:warning: Les mods sont des codes python exécuté directement, si un module contient du code malveillant, il sera exécuté dès lors que le jeu lui même n'aura fait que se lancer, pensez donc à vérifier le contenue du mod avant de l'installer :warning:

***
## Installer un mod

La structure du code est plutôt simple : le fichier `main.pyw` contient le "moteur" du jeu, c'est à l'intérieur qu'est géré le menu et donc le lancement d'une partie. Ce code, à son lancement, initialise tous les autre scripts contenue dans le dossier `/module`. 
Ainsi, pour installer un mod, il vous suffit de déposer dans ce dossier `/module` votre fichier python. Et voila ! Votre mod est à présent installé !

***
## Créer un mod

Pour créer un mod, la structure de votre module doit contenir obligatoirement une `class` qui contiendra le code en lui même de votre module. Cette class pour être chargé devra être ajouté à un dictionnaire nommé `classModule` en étant appelé. Par exemple : 
```Python
class Module():
    def __init__(self):
        pass

classModule["Module"] = Module()
```
Pourquoi faire cela ? Cela permet au moteur de pouvoir interagir simplement avec ces classes : en effet, le module d'affichage (`display.py`) est indispensable au jeu, puisqu'il permet de communiquer avec les joueurs, et cela permet de pouvoir interagir avec très clairement, par exemple pour afficher un texte : `classModule["display"].write("ici afficher un texte !")`.

Pour le programme, il est cependant nécessaire d'intégrer certaine fonction pour que le jeu puisse correctement les exécuter, par exemple au lancement du jeu, ainsi qu'une variable : ces fonctions sont `start` et <voir fonction de réinitialisation>, et la variable `self.defuse` permettant au jeu de déterminer si le module à bel et bien été désamorcé. Cela peut être arrangé de la façon suivante : 
```python
class Module():
    def __init__(self): # Très recommandé pour l'affichage même du module
        self.frame = LabelFrame(Fen, text = "Module") # Permet de créer l'encadré du module
        self.frame.grid(row = 1, column = 1, sticky = "NEWS") # Permet de le placer (vérifier à qu'il n'en n'écrase pas un autre !)

        self.label = Label(self.frame, text = "un texte random") # On y ajoute les objets que l'on veut.
        self.label.grid(row = 1, column = 1, sticky = "NEWS")


    def start(self):
        self.defuse = False # Cette valeur permet de connaître si le module est désactivé.

classModule["Module"] = Module()
```