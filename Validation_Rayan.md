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
je n'ai pas fait l'UML, c'est Noah qui à tout compléter et on a participer à la relecture.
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

```python
@@ -0,0 +1,17 @@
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

***

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation

_Expliquer votre apport dans le projet :_

* en pratique
* dans l’organisation

### 10. Séance 3 — Git

_Expliquer votre usage de Git :_

* format de noms de commits
* nombre de commits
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