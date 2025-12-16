# Validation individuelle

***

## Nom de l’étudiant
_Sauvenière, Eliott_

***

## Rédiger un cahier des charges fonctionnel
### 1. Séance 1 — Cahier des charges

J’ai contribué au projet à plusieurs niveaux : j’ai conçu et implémenté le système de score, développé le mini-jeu du parking, et réalisé une partie de la modélisation UML. J’ai également proposé l’idée de créer un jeu de plateau, imaginé certaines règles de fonctionnement du jeu, créé et structuré le dépôt GitHub contenant toutes les pages du projet, et mis en place le système de dés servant à gérer les mécaniques aléatoires du jeu.

***

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML

J’ai contribué à la création de l’UML en modélisant les parties liées au système de dés, au système de score, au mini-jeu et à une partie des contrôles.

***

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO

On utilise des utils, des fonctions avec des noms en camelcase et une bonne organisation du code.

### 4. Séance 2 — @property

```python
@property
    def joueur(self):
        return self._joueur
```

Lien du fichier score : [score.py](https://github.com/Eliott-web/projet_DEV2_/blob/28435dd032ae66103c7a2f02c1f3dfa407346c6d/main/score/score.py#L14)

### 5. Séance 2 — Containers

```python
        self._obstacles = [
            (2, 0),
            (2, 1),
            (3, 2),
            (4, 3)
        ]
```

Lien du fichier garage : [garage.py](https://github.com/Eliott-web/projet_DEV2_/blob/main/main/game_manager/mini_game/jeux/garage.py)

### 6. Séance 2 — Exception

```python
def on_press(self, key):
        try:
            if key.char == 'q':      # gauche
                self.left_pressed()
            if key.char == 'd':      # droite
                self.right_pressed()
            if key.char == 's':      # bas
                self.down_pressed()
            if key.char == 'z':      # haut
                self.up_pressed()
        except AttributeError:
            # Ignore les touches spéciales (shift, ctrl, etc.)
            pass
```

### 7. Séance 2 — Avancé

_Utilisation d’au moins trois fonctionnalités parmi :_

* expressions régulières
* filtres et maps
* fonctions lambda
* générateurs (hors property)
* décorateurs
* → Ajouter trois liens GitHub correspondant.

#### Voici mon décorateur :
```python
@joueur.setter
    def joueur(self, nouveau_nom):
        self._joueur = verifier_nom(nouveau_nom)
```


#### Voici mon générateur :
```python
import random

#Fonction qui simule un lancer de dé
multiplicateur = 1
def lancer_de():
    return random.randint(1, 3) * multiplicateur

#print('Tu as obtenu :', lancer_de())
```
Lien du fichier dès : [die.py](https://github.com/Eliott-web/projet_DEV2_/blob/main/main/plateau/die/die.py)

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires

Mes 2 test sont dans le même fichier

Le premier est le test pour tester le score :
```python
joueur1 = Score("Eliott")
```

Le deuxième est pour essayer le code console du jeu voiture :
```python
car = MiniGameGarage()
print(car)

car.start()
```

Lien du fichier test : [test.py](https://github.com/Eliott-web/projet_DEV2_/blob/main/copy/main%20avant%20console/test.py)

***

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation

_Expliquer votre apport dans le projet :_

#### En pratique
* J'ai créé le code du mini-jeu garage.py
* J'ai créé le principe de score. J'ai utilisé des utils et j'ai aussi créé un fichier pour vérifier le nom du joueur qui n'est pas utilisé pour le moment mais qui pourrait être déployer plus tard.
* J'ai créé le dès pour pouvoir faire avancer le pion aléatoirement grâce au module random [die.py](https://github.com/Eliott-web/projet_DEV2_/blob/main/main/plateau/die/die.py)
* J'ai créé le le système de contrôle de type ZQSD [controle_type_zqsd.py](https://github.com/Eliott-web/projet_DEV2_/blob/main/main/game_manager/mini_game/controls/control_type_zqsd.py)

#### Dans l’organisation
* J'ai fait la conception de tout le Github
* J'ai participé à la création de la majorité des règles


### 10. Séance 3 — Git

_Expliquer votre usage de Git :_

J'ai créer les pages du Wiki, j'ai créé le fichier copy

J'ai fait 32 commit mais c'est chaque fois des codes complètes fonctionnelle qui étaient commit
* utilisation de branches
* autres éléments pertinents

***

## Bonus

_Lister et expliquer, avec liens github, les éléments valorisants, par exemple:_

* Quantité de travail exceptionnelle
* Qualité du travail remarquable
* Concepts avancés bien utilisés
* Réalisation particulièrement intéressante → ajouter lien GitHub
* Explications claires et structurées
* Description sous forme de User Story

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

_Dernière mise à jour : [date]_