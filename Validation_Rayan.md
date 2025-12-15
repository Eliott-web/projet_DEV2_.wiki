# Validation individuelle

***

## Nom de l’étudiant
_Kinet, Rayan_

***

## Rédiger un cahier des charges fonctionnel
### 1. Séance 1 — Cahier des charges
j'ai donnée la majorité des idée et règles du jeu, le concept on l'a décidé ensemble.
***
oui je l'ai relue et on n'a tous mis en propre 
***

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML

_À quelles parties du diagramme de classes avez-vous collaboré ?_
_(Contenu et qualité suffisants.)_

J’ai fait le système de règles, leur stockage, la classe de base des règles, ainsi que la gestion de l’ajout et de la suppression des règles pendant le jeu.
***

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO
 j'ai réaliser un système de stockage rules() pour nos règles, on peut ajouter ou supprimer une règle, je n'ai pas encore fait tout le système de règle mais j'ai déjà fait le stockage.

### 4. Séance 2 — @property

_@property : utilisation des getters et setters._

je n'ai pas eu besoin d'utiliser des getters et des setters

### 5. Séance 2 — Containers

_Structures de données en Python (listes, dictionnaires, ensembles, tuples…)._

main/rules/rule_list.py

```python
list_rules = []
```

### 6. Séance 2 — Exception

_Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper._

je n'ai pas utiliser d'exeption pour mon projet


### 7. Séance 2 — Avancé

_Utilisation d’au moins trois fonctionnalités parmi :_

* expressions régulières
* filtres et maps
* fonctions lambda
* générateurs (hors property)
* décorateurs
* → Ajouter trois liens GitHub correspondant.

main/rules/rule_list.py
```python

 if not list_rules:
        raise Exception("Aucune règle chargée. Appelle load_rules() d'abord.")
    return random.choice(list_rules)

    if last_rule is None:
        # Premier tirage → aucune contrainte
        rule = random.choice(list_rules)
        last_rule = rule.__class__
        return rule

    # On filtre par classe et non par instance
    possible_rules = [r for r in list_rules if r.__class__ is not last_rule]

    # S'il n'y a plus d'autre règle (cas 1 règle)
    if not possible_rules:
        possible_rules = list_rules

    rule = random.choice(possible_rules)
    last_rule = rule.__class__
    return rule
```
## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires

_Deux spécifications bien rédigées._
_Deux tests unitaires pertinents._
[test_turbo](https://github.com/Eliott-web/projet_DEV2_/commit/8ef7dce14f911b6b88d7f69343a59b54fcb2469c#diff-f5b0a23597258eab514fc6711c8dae8b0833aa47a7bb15cea48e55904f1f4ed4)
```python

from main.rules.rules_def.Turbo_tchikita import TurBo
from main.plateau.die.die import lancer_de

# Lancer de départ
valeur_normale = lancer_de()
print("Valeur du dé normale :", valeur_normale)

# Crée l'instance de Turbo
regle = TurBo()

# Active la règle (multiplie par 2)
valeur_turbo = regle.on_add()
print("Valeur du dé avec Turbo :", valeur_turbo)

# Désactive la règle (divise par 2)
valeur_apres_removal = regle.on_remove()
print("Valeur du dé après désactivation :", valeur_apres_removal)
```
test_scoreX2 :
[test_scoreX2](https://github.com/Eliott-web/projet_DEV2_/commit/8ef7dce14f911b6b88d7f69343a59b54fcb2469c#diff-c84c6dbecefcd4105fd9e208823bf99248410b62cc916c8ec1dd967b2e23328cR1-R7)

``` python
from main.score.score import Score
from main.rules.rules_def.scorex2 import score2x # adapte le chemin selon ton projet

# Valeur de départ
Score.baseAddPoints = 10
print("Avant la règle :", Score.baseAddPoints)

# Crée l'instance de Score2x
regle = score2x()

# Exécute la règle
regle.on_add()

# Vérifie que le score a bien été doublé
print("Après exécution de Score x2 :", Score.baseAddPoints)
```
***

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation

_Expliquer votre apport dans le projet :_

* dans la pratique :

j'ai fait tous le système de règle, le stockage et ainsi que les règles
 
* dans l’organisation :

J’ai dû collaborer à plusieurs reprises avec les autres personnes de l’équipe afin de faire fonctionner les règles et le système de règles, pour qu’ils se lancent correctement après les mini-jeux et que mes règles interagissent correctement avec leur code.

### 10. Séance 3 — Git

_Expliquer votre usage de Git :_

J’ai fait plusieurs commits : j’en ai réalisé 18, et chaque commit regroupait plusieurs morceaux de code et fichiers.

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