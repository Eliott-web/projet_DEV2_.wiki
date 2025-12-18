## 📝 Cahier des charges – Projet Python

_Voici une proposition de template à compléter pour le cahier des charges. Vous pouvez l'adapter._

## 1. Contexte et définition du problème

Le projet vise à développer un **jeu de plateau interactif solo** codé en Python. L'originalité réside dans l'intégration de **mini-jeux rapides et d'évènements aléatoires** visant à modifier dynamiquement les règles du jeu.  

L'objectif est d'offrir une expérience utilisateur **farfelue et imprévisible**, forçant le joueur à s'adapter constamment à des conditions changeantes. Le jeu s'exécutera dans un environnement textuel 2D.

## 2. Objectifs du projet

* Créer un jeu de plateau farfelu à rythme rapide.
* Ajouter des événements imprévisibles, comme des règles qui changent à chaque mini-jeu.
* Assurer la rejouabilité avec des mini-jeux plus rapides et des bosses supplémentaires au second tour.

## 3. Périmètre et limites

### Inclus dans le projet :
* Jeu 2D avec plateau linéaire et chemins alternatifs.
* Mini-jeux courts (3 à 4 secondes).
* Système de points représentant argent et vie.
* Cases spéciales et aléatoires avec effets variés.
* Shop pour acheter des bonus.
* Règles farfelues et évolutives.

### Exclus du projet :
* 3D et multijoueur.
* Plus de 20 mini-jeux.
* Tours et cases illimités.
* Tout dépassement de la durée du projet.

## 4. Fonctionnalités attendues

### Fonctions principales :

* Mini-jeux avec durée courte et divers contrôles.
* Cases spéciales avec effets aléatoires (malus, bonus, esthétique, nouveau chemin).
* Système de règles additives (ex. inverser les touches, changer la langue).
* Plateau dynamique avec chemin principal et chemins alternatifs.
* Points (argent et vie) et shop.

### Fonctions secondaires (optionnelles) :

* un skin pour le pion.
* Algorithme moqueur pour ajouter de l’humour.

**Utilisateur concerné :** Joueur unique sur PC.
**Résultat attendu :** Une partie complète avec mini-jeux, événements aléatoires et règles farfelues qui se lance aléatoirement.

## 5. Contraintes techniques et autres

* Design graphique du plateau et des personnages.
* Gestion des problèmes de code (erreurs et bugs): 
  * Dans ce projet de groupe en Python, nous avons mis en place de nombreuses vérifications dans chaque fichier afin de limiter les erreurs. Nous avons réalisé beaucoup de tests unitaires pour nous assurer du bon fonctionnement des différentes parties du jeu de plateau. Lorsqu’un problème ou un bug apparaissait, les messages d’erreur et les tests nous permettaient d’identifier rapidement la source du problème et de le corriger efficacement. Cette approche nous a aidés à maintenir un code stable et fonctionnel tout au long du projet.
* Performance : les mini-jeux dure 10 secondes.
* Respect de la limite de temps du projet : oui ,nous avons respecter le délai

## 6. Données, stockage et intégration

* Texte et dialogues : python.
* Règles : stockage dans un array Python.
* Mini-jeux : sous forme de classes Python.
* Intégration de nouveaux contrôles et règles dynamiques dans le code.

## 7. Livrables et échéances

* Création de l'UML : 31/10/2025 --> 09/11/2025
* Création du CdC : 31/10/2025 --> 12/11/2025
* Création du MVP : 09/11/2025 --> 11/12/2025

## 8. Critères de validation / acceptation

_Préciser les critères permettant de juger le projet terminé et conforme._
_Exemples : rapidité, clarté, exactitude des résultats, conformité aux besoins._

## 9. Ressources et responsabilités

_Indiquer qui fait quoi, quels outils sont utilisés et les ressources disponibles (temps, matériel, etc.)._

## 10. Annexes

_Ajouter ici les maquettes, diagrammes, schémas, ou tout document complémentaire utile._