# Validation individuelle

***

## Nom de l’étudiant
_Kinet, Rayan_

***

## Rédiger un cahier des charges fonctionnel
### 1. Séance 1 — Cahier des charges
J’ai principalement rédigé la partie concernant les règles du jeu, notamment la création du système de règles global qui structure l’ensemble du gameplay. J’ai également proposé des idées pour des mécaniques de jeu, comme un magasin aléatoire et des règles bonus/malus. Ces concepts ont été discutés et validés en collaboration avec le groupe.
***

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML

_À quelles parties du diagramme de classes avez-vous collaboré ?_
_(Contenu et qualité suffisants.)_

J'ai modélisés le diagrammes de classe pour les composants suivants :

- le système de règles
- le stockage des règles 
- la classe de base des règles
- la gestion de l’ajout et de la suppression des règles pendant le jeu.

[UML](https://github.com/Eliott-web/projet_DEV2_/wiki#-2-concevoir-et-mod%C3%A9liser-une-solution-sur-base-dun-cahier-des-charges)
***

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO
 j'ai réaliser un système de stockage rules() pour nos règles, on peut ajouter ou supprimer une règle, je n'ai pas encore fait tout le système de règle mais j'ai déjà fait le stockage.

### 4. Séance 2 — @property

_@property : utilisation des getters et setters._

Dans ce projet, j’ai utilisé le décorateur @property afin d’encapsuler l’accès aux listes de règles actives et disponibles (list_rules et list_available_rules).
Cela permet de fournir une interface publique propre pour accéder à ces données, tout en gardant le contrôle sur leur modification.


1. [getters(@property)](https://github.com/Eliott-web/projet_DEV2_/blob/b6c5f3158467397555c0f6a170b570c84db1d1d5/main/rules/rule_list.py#L12)
```python
# ---------- GETTERS ----------
    @property
    def list_rules(self):
        return self._list_rules
```

Ce getter retourne la liste des règles actuellement actives.
L’attribut réel (_list_rules) reste protégé, ce qui évite toute modification directe non contrôlée depuis l’extérieur.

2. [setter](https://github.com/Eliott-web/projet_DEV2_/blob/b6c5f3158467397555c0f6a170b570c84db1d1d5/main/rules/rule_list.py#L21)
```python
  # ---------- SETTERS ----------
    @list_rules.setter
    def list_rules(self, value):
        if isinstance(value, list):
            self._list_rules = value

```

Dans ce setter, une vérification est effectuée afin de s’assurer que la valeur assignée est bien une liste.
Cela empêche l’attribution de types incorrects (ex : None, int, str) et garantit la cohérence des données du programme.

### 5. Séance 2 — Containers

_Structures de données en Python (listes, dictionnaires, ensembles, tuples…)._

main/rules/rule_list.py
[list_rules](https://github.com/Eliott-web/projet_DEV2_/commit/fffda5d27fc51f3ff086b7e6badea4596645eef4#diff-6cff4a1d27dc09a3bf69a42d671e4ee10479b9c32d750e276b4377e7568ac1a0)
```python
list_rules = []
```

### 6. Séance 2 — Exception

_Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper._

* [Exception1](https://github.com/Eliott-web/projet_DEV2_/blob/b6c5f3158467397555c0f6a170b570c84db1d1d5/main/rules/rule_list.py#L36)

```python
def add_rule(rule: Rule):
    """Ajoute une règle à la liste active et la retire des règles disponibles"""
    try:
        if rule in manager.list_available_rules:
            manager.list_available_rules.remove(rule)
        manager.list_rules.append(rule)
        rule.on_add()
    except Exception as e:
        print("Erreur lors de l'ajout de la règle :", e)
```

* [Exception2](https://github.com/Eliott-web/projet_DEV2_/blob/b6c5f3158467397555c0f6a170b570c84db1d1d5/main/rules/rule_list.py#L47)

```python
def remove_rule(rule: Rule):
    """Retire une règle de la liste active et la remet dans les règles disponibles"""
    try:
        if rule in manager.list_rules:
            manager.list_rules.remove(rule)
            rule.on_remove()
            if rule not in manager.list_available_rules:
                manager.list_available_rules.append(rule)
    except Exception as e:
        print("Erreur lors de la suppression de la règle :", e)
```

### 7. Séance 2 — Avancé

_Utilisation d’au moins trois fonctionnalités parmi :_

* expressions régulières
* filtres et maps
* fonctions lambda
* générateurs (hors property)
* décorateurs
* → Ajouter trois liens GitHub correspondant.

J’ai utilisé le décorateur @property pour encapsuler l’accès à la liste des règles actives (list_rules).
Cela permet de lire la liste via un getter sans accéder directement à l’attribut interne, protégeant ainsi les données tout en respectant les principes de la programmation orientée objet.

a.[Decorateur](https://github.com/Eliott-web/projet_DEV2_/blob/b6c5f3158467397555c0f6a170b570c84db1d1d5/main/rules/rule_list.py#L13)
```python
 @property
    def list_rules(self):
        return self._list_rules
 
```

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires

_Deux spécifications bien rédigées._
_Deux tests unitaires pertinents._


Test : Règle du Dé Maudit ([de maudit](https://github.com/Eliott-web/projet_DEV2_/blob/b6c5f3158467397555c0f6a170b570c84db1d1d5/test_unitaire1.py#L9))

Ce test valide le bon fonctionnement de la règle Dé Maudit, qui inverse l’effet du dé sur le déplacement du joueur. Lorsque la règle est active, le joueur recule au lieu d’avancer. Lorsque la règle est retirée, le dé retrouve son comportement normal

PRE :

- Le dé fonctionne normalement.

- Le multiplicateur du dé est initialisé à 1, ce qui permet au joueur d’avancer lors d’un lancer.

POST :

- Après l’activation de la règle (on_add), le multiplicateur du dé passe à -1, ce qui inverse le déplacement du joueur (recul).

- Après la suppression de la règle (on_remove), le multiplicateur revient à 1 et le dé fonctionne à nouveau normalement.
```python
def test_de_maudit(self):
        """
        Spécifications :
        PRE : Le dé fonctionne normalement et permet d’avancer.
        POST : Après activation, chaque lancer fait reculer le joueur.
               Après suppression, le dé redevient normal.
        """
        from main.rules.rules_def.de_maudit import de_mauidit

        rule = de_mauidit()
        rule.on_add()
        self.assertEqual(die.multiplicateur, -1)

        rule.on_remove()
        self.assertEqual(die.multiplicateur, 1)

```
Test : Règle Malus Dé ([Malus de](https://github.com/Eliott-web/projet_DEV2_/blob/b6c5f3158467397555c0f6a170b570c84db1d1d5/test_unitaire1.py#L26))

Ce test vérifie la règle Malus Dé, qui empêche temporairement le joueur d’avancer en annulant complètement l’effet du dé. Une fois la règle supprimée, le joueur peut à nouveau se déplacer normalement.

PRE :

- Le joueur peut avancer normalement grâce au dé.

- Le multiplicateur du dé est initialisé à 1.

POST :

- Après l’activation de la règle (on_add), le multiplicateur du dé est mis à 0, ce qui empêche tout déplacement du joueur.

- Après la suppression de la règle (on_remove), le multiplicateur est rétabli à 1, permettant au joueur d’avancer de nouveau.

```python
 def test_malus_de(self):
        """
        Spécifications :
        PRE : Le joueur peut avancer avec le dé.
        POST : Après activation, le joueur n’avance plus.
               Après suppression, le joueur peut à nouveau avancer.
        """
        from main.rules.rules_def.malus_de import MalusDe

        rule = MalusDe()
        rule.on_add()
        self.assertEqual(die.multiplicateur, 0)

        rule.on_remove()
        self.assertEqual(die.multiplicateur, 1)
```
***

# Comprendre et participer à l’organisation d’un projet informatique

## 9. Séance 3 — Participation

### Expliquer votre apport dans le projet :_

### dans la pratique :


Système de règles

- J’ai développé l’intégralité du système de règles du projet.
- Il permet de définir, gérer et appliquer les différentes règles.

Tests unitaires des règles

- J’ai également réalisé un grand nombre de tests unitaires pour chaque règle afin de vérifier leur bon fonctionnement dans tous les cas possibles.

- Ces tests permettent :

  * de s’assurer que chaque règle fonctionne correctement

  * de détecter rapidement les régressions

  * de garantir la fiabilité du gameplay lors des modifications du code

- Chaque règle possède ses propres tests, ce qui rend le système robuste et facile à déboguer.


Fichier d’affichage des règles

- J’ai également créé un fichier rules qui centralise et décrit l’ensemble des règles du mini-jeu.

- Ce fichier est utilisé comme base pour :

  * afficher les règles au joueur

  * garder une trace claire et structurée des règles du jeu

- L’affichage visuel des règles dans le mini-jeu a ensuite été repris et implémenté par un autre membre de l’équipe, à partir du fichier que j’ai conçu.
 
### dans l’organisation :

Collaboration avec l’équipe

- Pour concevoir le système de règles, j’ai dû analyser et comprendre le code des autres membres du groupe (mini-jeux, entités, systèmes existants).

- Même si j’ai entièrement écrit le code des règles moi-même, j’ai travaillé en collaboration avec l’équipe afin de :

  *  comprendre leurs systèmes

  *  adapter les règles à leur fonctionnement

  *  assurer une bonne intégration globale dans le projet

- Cette collaboration a été essentielle pour garantir que les règles soient compatibles avec tous les mini-jeux.

### 10. Séance 3 — Git

_Expliquer votre usage de Git :_

J’ai fait plusieurs commits : j’en ai réalisé 24, et chaque commit regroupait plusieurs morceaux de code et fichiers.

***

## Bonus

Lister et expliquer, avec liens github, les éléments valorisants, par exemple:_

J’ai développé le système de règles du jeu de plateau, centralisant toutes les règles dans un fichier dédié. Chaque règle est appliquée de manière aléatoire après un mini-jeu et retirée après le suivant. J’ai validé leur fonctionnement grâce à de nombreux tests unitaires et conçu le système pour qu’il s’intègre avec le reste du projet, tout en restant modulable, clair et facilement extensible.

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

_Dernière mise à jour : 20/12/2025