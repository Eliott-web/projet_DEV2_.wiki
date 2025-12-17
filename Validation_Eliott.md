# 📝Validation individuelle

***

## Nom de l’étudiant
_Sauvenière, Eliott_

***

## Rédiger un cahier des charges fonctionnel
### 1. Séance 1 — Cahier des charges

J'ai participé activement à la phase de conception. Mes contributions principales incluent :
* **Proposition initiale :** J'ai participé à initié l'idée de développer un jeu de plateau autour de la thématique choisie.
* **Architecture du dépôt :** J'ai créé et structuré le dépôt du **GitHub** pour organiser de manière logique toutes les ressources du projet.
* **Implémentation de fonctionnalités clés :** 
  * Conception et implémentation du **système de score**.
  * Développement du **mini-jeu garage** (```garage.py```).
  * Mise en place du **système de dés** pour gérer l'aléatoire des mouvements et des actions.
* **Modélisation UML :** J'ai contribué à la modélisation des composants principaux (dés, score, mini-jeu et contrôles).
 
***

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML

J'ai modélisés le diagrammes de classe pour les composants suivants :
* Le système de dés(```die```).
* Le système de score.
* Le mini-jeu parking.
* Une partie des contrôles utilisateurs.

***

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO

J’ai appliqué les principes de la POO en utilisant des classes, en organisant le code en modules clairs (```utils```) et en choisissant de bons noms de fonctions explicites (comme ```ajouterPoint```).

### 4. Séance 2 — @property
J'ai utilisé le décorateur ```@property``` pour encapsuler l'accès à l'attribut ```joueur```, permettant une interface publique propre et le contrôle des modifications via un ```setter```

```@property``` :
```python
@property
    def joueur(self):
        return self._joueur
```
Lien du fichier score : [score.py](https://github.com/Eliott-web/projet_DEV2_/blob/28435dd032ae66103c7a2f02c1f3dfa407346c6d/main/score/score.py#L14)

```setter``` **(ajouté à cette section pour la cohérence)** :
```python
@joueur.setter
    def joueur(self, nouveau_nom):
        self._joueur = verifier_nom(nouveau_nom)
```

### 5. Séance 2 — Containers
J’ai utilisé une **liste de tuples** pour stocker les coordonnées des obstacles dans le mini-jeu du garage, ce qui constitue une structure de données claire et optimisée pour représenter des positions fixes. (Cette fonctionnalité n’est pas implémentée dans le projet, mais pourrait l’être ultérieurement.)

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
J'ai utilisé plusieurs fonctionnalités avancées en python.

a. **Décorateurs** (```@joueur.setter```)  

_Déjà mentionné en section 4._ J'utilise le décorateur pour associer une logique de validation (via ```verifier_nom```) à l'affectation de l'attribut.

```python
@joueur.setter
    def joueur(self, nouveau_nom):
        self._joueur = verifier_nom(nouveau_nom)
```
b. **Fonction avec module standard** (```random```)  

J'ai utilisé le module standard ```random``` pour simuler un lancer de dé dans la fonction ```lancer_de()```, introduisant l'aléatoire nécessaire pour la mécanique du jeu de plateau.

```python
import random

#Fonction qui simule un lancer de dé
multiplicateur = 1
def lancer_de():
    return random.randint(1, 3) * multiplicateur
```
Lien du fichier dès : [die.py](https://github.com/Eliott-web/projet_DEV2_/blob/main/main/plateau/die/die.py)

c. **Fonction de validation** (```verifier_nom```) **dans un module** ```utils```  

J'ai développé une fonction de validation (```verifier_nom```) dans un module d'utilitaires (```utils```) pour garantir la qualité des données, bien que son déploiement soit prévu pour une phase ultérieur.

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires
J'ai utilisé le fichier ```test.py``` pour vérifier mes fonctionnalités que j'avais développées.  

Le fichier de test contient :

* **Test du score :** Vérification de l'instanciation de l'objet ```Score```.
```python
joueur1 = Score("Eliott")
```

* **Test du mini-jeu :** Vérification du lancement et de l'affichage du mini-jeu de la voiture.
```python
car = MiniGameGarage()
print(car)

car.start()
```

Lien du fichier test : [test.py](https://github.com/Eliott-web/projet_DEV2_/blob/main/copy/main%20avant%20console/test.py)

***

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation

#### 🛠️ **Apport Technique**
* **Mini-jeu garage (```garage.py```) :** Développement complet du code du mini-jeu interactif, incluant la gestion des mouvements et des obstcales.
* **Système de score (```score.py```) :** Conception et mise en place de la logique de score, y compris le développement d'un module pour la validation du pseudo du joueur (qui n'est pas encore implémenté dans le jeu).
* **Mécanique d'aléatoire (```die.py```) :** Créationdu système de dés basé sur le module ```random``` pour intégrer l'aléatoire nécessaire aux déplacement sur le plateau..
* **Gestion de contôle :** Implémentation du système de contrôle de type **ZQSD** (```controle_type_zqsd.py```) pour interagir avec le mini-jeu.

#### 🧭 **Organisation et Conception**
* **Documentation du projet (Wiki) :** J'ai initié, conçu et rédigé la plus part des pages du **Wiki**, couvrant à la fois la documantation générale du projet et la structure des validations individuelles et aussi du **Cahier des charges**.
* **Architecture du dépot GitHub :** J'ai géré la **conception et l'arborescence complète du dép**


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