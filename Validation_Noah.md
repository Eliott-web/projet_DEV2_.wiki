# Validation individuelle

***

## Nom de l’étudiant
_Ketels, Noah_

***

## Rédiger un cahier des charges fonctionnel
### 1. Séance 1 — Cahier des charges

Création des classes:
* [Pion](https://github.com/Eliott-web/projet_DEV2_/blob/dec9b15fd5b2987e4bde9be3e32a55f96fb12529/main/plateau/pion/pion.py#L4)
* [Path](https://github.com/Eliott-web/projet_DEV2_/blob/dec9b15fd5b2987e4bde9be3e32a55f96fb12529/main/plateau/path/path.py#L1)
* [Plateau](https://github.com/Eliott-web/projet_DEV2_/blob/dec9b15fd5b2987e4bde9be3e32a55f96fb12529/main/plateau/plateau.py#L1)
* [Case](https://github.com/Eliott-web/projet_DEV2_/blob/dec9b15fd5b2987e4bde9be3e32a55f96fb12529/main/plateau/case/case.py#L1)

Ajout de système dans le plateau, pour stocker un pion et des chemins, j'ai également créé un [fichier Utils](https://github.com/Eliott-web/projet_DEV2_/blob/dec9b15fd5b2987e4bde9be3e32a55f96fb12529/main/plateau/plateau_utils.py#L1), qui permet de faire avancer le pion sur les chemins de manière simple.

***

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML

* J'ai fait la partie entité et ses sous classes.
* Les class pour les coordonnés.
* La partie sur le plateau, les chemins etc...
* Une partie des contrôles (space et ControleType)
* La partie du GUIWidget et ses enfants.
* Et MiniGame

***

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO

J'ai fait pleins de [utils](https://github.com/Eliott-web/projet_DEV2_/blob/3c01b355a216e2c822728a3d317056d35d262185/main/plateau/plateau_utils.py) dans mon code, tout mes fichiers et les fichiers des autres membres du groupes. Ainsi que pleins de commentaires, afin de garder mes systèmes utilisables et lisibles pour tout le monde.

### 4. Séance 2 — @property

_@property : utilisation des getters et setters._

Toutes les classes rattaché au plateau, en est équipé. (Pion,Plateau,Path...)

[Un exemple juste ici.](https://github.com/Eliott-web/projet_DEV2_/blob/28435dd032ae66103c7a2f02c1f3dfa407346c6d/main/plateau/pion/pion.py#L35C4-L35C14)

### 5. Séance 2 — Containers

_Structures de données en Python (listes, dictionnaires, ensembles, tuples…)._

J'ai utilisé des tuples pour stocker les tailles de hitbox dans la class [Hitbox](https://github.com/Eliott-web/projet_DEV2_/blob/015dc1a8be2f1c318381c9d09fb1458881af6ba5/main/game_manager/mini_game/entities/hitbox.py#L4)

### 6. Séance 2 — Exception

_Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper._

Je m'en suis servi dans la class [Plateau](https://github.com/Eliott-web/projet_DEV2_/blob/3c01b355a216e2c822728a3d317056d35d262185/main/plateau/plateau.py#L25) Afin d'éviter des problèmes de None et d'éléments inexistants.
F
### 7. Séance 2 — Avancé

_Utilisation d’au moins trois fonctionnalités parmi :_

* expressions régulières
* filtres et maps
* fonctions lambda
* générateurs (hors property)
* décorateurs

Je m'en suis servi dans path:

* [Décorateur](https://github.com/Eliott-web/projet_DEV2_/blob/6ecbc29430dd8a7d74dd442429c9cbce81c8d3bb/main/plateau/path/path.py#L32)
* [Expression régulière](https://github.com/Eliott-web/projet_DEV2_/blob/6ecbc29430dd8a7d74dd442429c9cbce81c8d3bb/main/plateau/path/path.py#L22C8-L22C58)
* [Fontion lambda](https://github.com/Eliott-web/projet_DEV2_/blob/6ecbc29430dd8a7d74dd442429c9cbce81c8d3bb/main/plateau/path/path.py#L54)

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires

Pour la class Hitbox, une sécurité était importante j'ai mis beaucoup de pre et posts dans la majorité des [Fonctions utilitaires](https://github.com/Eliott-web/projet_DEV2_/blob/6ecbc29430dd8a7d74dd442429c9cbce81c8d3bb/main/game_manager/mini_game/entities/hitbox.py#L59)

***

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation

_Expliquer votre apport dans le projet :_

* # en pratique :

* J'ai fait le système de plateau dynamique (il peut contenir plusieurs chemins et pion)
 [Plateau](https://github.com/Eliott-web/projet_DEV2_/blob/dec9b15fd5b2987e4bde9be3e32a55f96fb12529/main/plateau/plateau.py#L1)
* Le système d'affichage et widgets, en gros j'ai fait un class ImageWidget où on peut attribuer une texture ainsi qu'un position et une taille et ça va s'afficher un temps réel. Y a aussi un TextWidget. Avec l'aide d'un manageur de Widget, c'est littéralement un moteur graphique. (Toutes les textures sont dans /assets) [ImageWidget](https://github.com/Eliott-web/projet_DEV2_/blob/dec9b15fd5b2987e4bde9be3e32a55f96fb12529/main/gui/widget/image.py#L7) [TextWidget](https://github.com/Eliott-web/projet_DEV2_/blob/dec9b15fd5b2987e4bde9be3e32a55f96fb12529/main/gui/widget/text.py#L7) [Widget Manager](https://github.com/Eliott-web/projet_DEV2_/blob/dec9b15fd5b2987e4bde9be3e32a55f96fb12529/main/gui/widget/manager.py#L4) [L'utilisation du widget manager](https://github.com/Eliott-web/projet_DEV2_/blob/dec9b15fd5b2987e4bde9be3e32a55f96fb12529/main/gui/fenetre.py#L49)

* Système d'entité, y a une class mob qui est également à la base de beaucoup de mini jeu, elles possède des attributs comme une gravité et pleins d'autres fonctions utilitaires qui permet de les faire bouger dans tout les sens. On peut aussi leur attribuer une image, en fonction de leur mouvements, l'image va être modifier, par exemple si l'entité va vers le haut, l'image va s'incliner vers le haut, si l'entité va vers l'arrière, l'image va se retourner... Afin également de rajouter de la collision, la class mob est enfant de la class hitbox. [La class mob](https://github.com/Eliott-web/projet_DEV2_/blob/dec9b15fd5b2987e4bde9be3e32a55f96fb12529/main/game_manager/mini_game/entities/mobs/mob.py#L6) [La class hitbox](https://github.com/Eliott-web/projet_DEV2_/blob/dec9b15fd5b2987e4bde9be3e32a55f96fb12529/main/game_manager/mini_game/entities/hitbox.py#L3)

* J'ai également fait la base pour les mini-jeux, à l'aide d'un class abstraites avec plusieurs fonctions qui doivent être Override par les class enfants, comme la condition de victoire, un système de loop, avec un taux de rafraichissement qu'on peut modifier etc... En combinant ça avec des entités, on a un mini jeu fonctionnel. Dont le jeu super mario que j'ai fait. [MiniJeux](https://github.com/Eliott-web/projet_DEV2_/blob/dec9b15fd5b2987e4bde9be3e32a55f96fb12529/main/game_manager/mini_game/mini_game.py#L9) [Super mario](https://github.com/Eliott-web/projet_DEV2_/blob/dec9b15fd5b2987e4bde9be3e32a55f96fb12529/main/game_manager/mini_game/jeux/mario.py#L10)

* Le menu principale avec le plateau a, en partie, été fait par moi même à l'aide de tout les systèmes mentionnés en haut et de ceux des autres membres de l'équipe. [PlateauMenu](https://github.com/Eliott-web/projet_DEV2_/blob/dec9b15fd5b2987e4bde9be3e32a55f96fb12529/main/main_loop/plateau_menu.py#L20)

* Le système de contrôles en mode Interface a également été fait par moi, c'est une class abstraite dans le but de faire des classes enfants pour les différents types de contrôles dont une aurait besoin pour les mini jeux. Dans les classes enfants, j'ai fait le type de contrôle avec la barre d'espace. [Control getter](https://github.com/Eliott-web/projet_DEV2_/blob/dec9b15fd5b2987e4bde9be3e32a55f96fb12529/main/game_manager/mini_game/controls/controls_getter.py#L3) [ControlTypeSpace](https://github.com/Eliott-web/projet_DEV2_/blob/dec9b15fd5b2987e4bde9be3e32a55f96fb12529/main/game_manager/mini_game/controls/control_type_space.py#L4)

* # dans l’organisation: 

* J'ai insisté auprès de mes camarades afin que chacun fasse un fichier utils pour chacun des systèmes. J'ai également aidé afin d'assigner les tâches à faire aux autres membres. Et étant donné que j'ai fait le menu principale, j'ai grandement du collaborer avec mes associés afin de permettre l'association de tout les systèmes. 

### 10. Séance 3 — Git

_Expliquer votre usage de Git :_

* J'ai commit 36 fois, dans l'idéal à chaque fois que je finissais un système, je l'envoyais. Vers là fin, j'ai réglé un conflit de branches entre le travail de Rayan et Moi. Je suis toujours resté sur la branche principale

***

## Bonus

_Lister et expliquer, avec liens github, les éléments valorisants, par exemple:_

* Le moteur de jeu:

[Le moteur de jeu](https://github.com/Eliott-web/projet_DEV2_/blob/6ecbc29430dd8a7d74dd442429c9cbce81c8d3bb/main/game_manager/mini_game/mini_game.py) et [le moteur graphique](https://github.com/Eliott-web/projet_DEV2_/blob/6ecbc29430dd8a7d74dd442429c9cbce81c8d3bb/main/gui/widget/manager.py) permettent de réaliser des mini jeux bien plus complexes que ce qu'on a fait. Ca en plus avec plusieurs interfaces dynamique, rien n'est hard coded et tout est affiché en temps réel, ça m'a pris beaucoup de temps et j'en suis particulièrement fier.

#### _Exemples supplémentaires possibles :_

* Application communiquant via des sockets
* Application exploitant une base de données
* Architecture de type MVW (Model-View-Whatever) avec plusieurs interfaces synchrones
* Programmation concurrente
* Packaging complet d’une application (exécutable autonome)
* Mise en place d’un système de logs adéquat
* Workflow collaboratif Git (branches parallèles)
* Automatisation d’étapes DevOps (CI/CD)
* Pipeline avec GitHub Actions
* Script automatisant des tâches système
* ...

***

_Dernière mise à jour : [15-12-25]_