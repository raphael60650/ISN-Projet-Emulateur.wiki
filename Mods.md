# Mods
Un mod est une modification communautaire d'un jeu afin d'y ajouter un contenu. Cela permet aux joueurs de pouvoir ajouter leur concept à un jeu qu'il apprécie. Même si le projet n'est pas destiné à devenir un AAA et que ce n'est qu'un projet d'informatique, nous avons pensé cela important d'avoir un programme simple pour un joueur à moduler à sa guise. Voici alors comment installer ou créer un mod: 

:warning: Les mods sont des codes python exécutés directement, si un module contient du code malveillant, il sera exécuté dès lors que le jeu lui-même n'aura fait que se lancer, pensez donc à vérifier le contenu du mod avant de l'installer :warning:

***
## Installer un mod

La structure du code est plutôt simple : le fichier `main.pyw` contient le "moteur" du jeu, c'est à l'intérieur qu'est géré le menu et donc le lancement d'une partie. Ce code, à son lancement, initialise tous les autres scripts contenus dans le dossier `/module`. 
Ainsi, pour installer un mod, il vous suffit de déposer dans ce dossier `/module` votre fichier python. Et voilà ! Votre mod est à présent installé !

***
## Créer un mod

Pour créer un mod, la structure de votre module doit contenir obligatoirement une `class` qui contiendra le code en lui-même de votre module. Cette class pour être chargé devra être ajouté à un dictionnaire nommé `classModule` en étant appelé. Par exemple : 
```Python
class Module():
    def __init__(self):
        pass

classModule["Module"] = Module()
```
Pourquoi faire cela ? Cela permet au moteur de pouvoir interagir simplement avec ces classes : en effet, le module d'affichage (`display.py`) est indispensable au jeu, puisqu'il permet de communiquer avec les joueurs, et cela permet de pouvoir interagir avec très clairement, par exemple pour afficher un texte : `classModule["display"].write("ici afficher un texte !")`.

Pour le programme, il est cependant nécessaire d'intégrer certaines fonctions pour que le jeu puisse correctement les exécuter, par exemple au lancement du jeu, ainsi qu'une variable : ces fonctions sont `start` et `reset`, ainsi que la variable `self.defuse` permettant au jeu de déterminer si le module a bel et bien été désamorcé. Cela peut être arrangé de la façon suivante : 
```python
class Module():
    def __init__(self): # Très recommandé pour l'affichage même du module
        self.frame = LabelFrame(Fen, text = "Module") # Permet de créer l'encadré du module
        self.frame.grid(row = 1, column = 1, sticky = "NEWS") # Permet de le placer (vérifier à qu'il n'en n'écrase pas un autre !)

        self.label = Label(self.frame, text = "un texte random") # On y ajoute les objets que l'on veut.
        self.label.grid(row = 1, column = 1, sticky = "NEWS")


    def start(self): # Fonction éxécuté lorsque qu'une partie est lancé
        self.defuse = False # Cette valeur permet de connaître si le module est désactivé.

    def reset(self): # Fonction éxécuté lorsque qu'une partie se fini (défaite ou victoire)
        self.label.config(text = "un texte random affiché au reset")

classModule["Module"] = Module()
```
Une fois votre code fait, vous pouvez tester votre module, et voila ! Vous avez créé un mod !
Cependant, il se peut que vous ayez besoin de plus de ressource, comme par exemple la difficulté sur laquelle est réglé le jeu, ou le nombre de vies configuré. Pour cela, vous avez besoin d'avoir accès au moteur du jeu qui le contient, c'est-à-dire la class `App`. Cette class contient la variable `App.config`, soit un dictionnaire contenant les paramètres, la valeur sur laquelle il est défini et enfin l'ensemble des possibilités que le joueur peut régler. Cette configuration est sauvegardée dans le fichier `config.pickle` et est chargé au lancement du programme. Un fichier enregistré avec la librairie `pickle` est assez difficile à lire, alors il y a la version claire disponible dans le même dossier, `config.json`, contenant les mêmes données que le précédent mais sous le format json, plus facile à lire. Il devrait ressembler à cela : 
```Python
{
"Difficulté": 		{"Value": "Normal", 	"Available": ["Facile", "Normal", "Difficile"]},
"Vie":			{"Value": 3, 		"Available": [1,2,3,4,5,6,7,8,9,10]},
"Temps":		{"Value": 180, 		"Available": [30,45,60,"..."]},
"Bonus de temps":	{"Value": 30, 		"Available": [0,10,20,30,"..."]}
}
```
En cas de corruption du fichier `config.pickle`, ce fichier sera automatiquement recréé à partir de `config.json`. Ainsi, il est possible d'avoir accès à un paramètre à partir d'un module en utilisant `App.config["Paramètre"]["Value"]`. Par exemple, pour connaître la difficulté, il faudra utiliser `App.config["Difficulté"]["Value"]`, qui renvoie avec cette configuration "Normal"

Vous avez surement remarqué que les `LabelFrame` dans le code on un style et une taille spécifique. Leur largeur et leur longueur valent toutes deux 180px, la bordure autour est de 4px, ils sont codés pour ne pas s'étendre en fonction des autres `LabelFrame` adjacents, et enfin leurs widgets sont centrés dans la case. Cela est réalisé avec les précisions suivantes sur la déclaration de `self.frame` : 
```Python
self.frame = LabelFrame(Fen, text = "nom du module", width = 180, height = 180, borderwidth = 4)
self.frame.grid(row = None, column = None, sticky = "NEWS")
self.frame.grid_propagate(0) # Force le LabelFrame à ne pas changer de taille
self.frame.grid_columnconfigure(1, weight = 1) # Les objets sur la première colonne seront centrés
```
On espère recevoir vos meilleures idées de mods et que vous vous amuserez à les créer, qui sait, peut-être pour votre futur projet d'ISN ?