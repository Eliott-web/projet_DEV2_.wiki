## 📝 Cahier des charges – Projet Python

_Voici une proposition de template à compléter pour le cahier des charges. Vous pouvez l'adapter._

## 1. Contexte et définition du problème

Le projet vise à développer un **jeu de plateau interactif solo** codé en Python. L'originalité réside dans l'intégration de **mini-jeux rapides et d'évènements aléatoires** visant à modifier dynamiquement les règles du jeu.  

L'objectif est d'offrir une expérience utilisateur **farfelue et imprévisible**, forçant le joueur à s'adapter constamment à des conditions changeantes. Le jeu s'exécutera dans un environnement textuel 2D.

## 2. Objectifs du projet

* Créer un jeu de plateau farfelu à rythme rapide.
* Ajouter des événements imprévisibles, comme des règles qui changent à chaque mini-jeu.
* Assurer la rejouabilité avec des mini-jeux.
* créer un système d'inventaire pour stocker nos items qu'on achète au magasin qui apparaît aleatoirement sur le plateau.

## 3. Périmètre et limites

### Inclus dans le projet :
* Jeu 2D avec plateau linéaire
* Mini-jeux qui durent 10 secondes.
* Système de points représentant argent et vie.
* Shop pour acheter des bonus.
* Règles farfelues et évolutives.

### Exclus du projet :
* 3D et multijoueur.
* Plus de 20 mini-jeux.
* Tours et cases illimités.
* Tout dépassement de la durée du projet.
* deux skins pour le pion
* chemin alternative
* des cases spéciaux avec des cases évènements 

## 4. Fonctionnalités attendues

### Fonctions principales :

* Mini-jeux avec durée courte et divers contrôles.
* case magasin aleatoire.
* Système de règles additives (ex. reculer de plusieurs cases, le temps des mini-jeux sont plus court,...).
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

### Fonctionnement global du jeu :

  * Le joueur peut lancer le dé et avancer sur le plateau.

  * Les cases spéciales (mini-jeux, magasin, ajout ou suppression de règles) fonctionnent correctement.

### Mini-jeux :

  * Chaque mini-jeu se lance automatiquement après un lancer de dé lorsque c’est prévu.

  * La durée et les effets des mini-jeux s’adaptent correctement aux règles temporaires ou aléatoires (bonus, malus ou limitation de temps) et disparaissent correctement après le mini-jeu suivant si nécessaire.

  * Les scores ou conséquences des mini-jeux sont correctement appliqués (gain ou perte de points/temps) selon les règles en vigueur.

### Règles et effets :

  * Les règles additionnelles sont appliquées ou supprimées correctement après chaque tour.

  * Les bonus et malus (ex. : x2 pour le lancer de dé, recul, mini-jeu en temps réduit) fonctionnent comme prévu et disparaissent au bon moment si elles sont temporaires.

### Magasin et inventaire :

  * Le joueur peut accéder au magasin et acheter des items.

  * Les items ont les effets corrects sur les lancers de dé ou les mini-jeux.

  * L’inventaire se met à jour correctement après chaque achat ou utilisation d’item.

### Score et vie :

  * Les points et la vie sont correctement comptabilisés tout au long du jeu.

  * Le jeu se termine si la vie tombe à zéro ou si une condition de fin de jeu est atteinte.

### Interface et lisibilité :

  * Les informations affichées (points, vie, inventaire, règles actuelles) sont claires pour le joueur.

  * Les messages d’action et de résultat sont compréhensibles.

### Stabilité et absence d’erreurs :

  * Le jeu ne plante pas pendant les lancers de dé, les mini-jeux ou les achats.

  * Les erreurs ou exceptions sont gérées (ex. : inventaire vide, achat impossible).



## 9. Ressources et responsabilités

### Équipe et responsabilités :

  * Noah : création du plateau, développement des mini-jeux et de l’interface graphique.

  * Eliott : gestion du score, contrôle des déplacements avec ZQSD, gestion du dé et application des règles.

  * Rayan : définition et application des règles du jeu, gestion de l’inventaire des règles. Exemple de règles : mini-jeu “hard” (temps réduit), score x2 (points gagnés ou perdus multipliés).

  * Emilien : implémentation du magasin, des objets et gestion de l’inventaire du joueur.

### Outils utilisés :

  * Python : langage de programmation principal.

  * Pygame : pour l’interface graphique et la gestion des événements (clavier, clics, affichage).

  * Logiciels de code : Visual Studio Code et PyCharm.

### Ressources disponibles :

  * Temps : environ 6 à 7 semaines de travail effectif sur le projet, réparties sur 2 mois.

  * Matériel : ordinateurs avec Pygame installé, images pour les cases, objets et mini-jeux.

  * Documentation : tutoriels Pygame et documents de conception du jeu.

## 10. Annexes
### UML : 

<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/d7c698bf-161c-4f55-bbaf-9b9ecd2df28b" />

🖼️ Représentation de l'Objectif Visuel : 

<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/fc668407-388a-4ab4-a976-37ba5e49ef58" />
