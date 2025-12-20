# 🕹️ Page principale du projet : 

_Pour chacun des points, expliquer ce que vous avez réalisé et compléter de manière adéquate._

*******

## Infos


### Membres du groupe

* Étudiant 1 — Eliott Sauvenière
* Étudiant 2 — Noah Ketels
* Étudiant 3 — Rayan Kinet
* Étudiant 4 — Emilien Henskens

**🎯 Sujet et Concept du Jeu**

Nous développons un **jeu de plateau farfelu** au rythme très rapide, jouable en solo sur console Python.  

L'originalité du projet repose sur l'introduction d'**événements imprévisibles** en cours de partie, tels que :
* Le changement dynamique des règles du jeu.
* La modification des contrôles des mini-jeux.  

Le but est de proposer une expérience ludique et décalée où le joueur doit s'adapter constamment.
    
***

## Validations individuelles

Veuillez consulter les pages Wiki individuelles pour le détail des contributions de chacun :
* [Validation Étudiant 1 – Eliott Sauvenière](https://github.com/Eliott-web/projet_DEV2_/wiki/Validation_Eliott)
* [Validation Étudiant 2 – Noah Ketels](https://github.com/Eliott-web/projet_DEV2_/wiki/Validation_Noah)
* [Validation Étudiant 3 – Rayan Kinet](https://github.com/Eliott-web/projet_DEV2_/wiki/Validation_Rayan)
* [Validation Étudiant 4 – Emilien Henskens](https://github.com/Eliott-web/projet_DEV2_/wiki/Validation_Emilien)


***


## Projet

### 🚧 1. Rédiger un cahier des charges fonctionnel
#### 1.1 Cahier des Charges

* **Description :** Le Cahier des Charges (CdC) exprime le besoin client de manière claire et précise, définissant les fonctionnalités attendues (mini-jeux, système de score, etc.) et les contraintes non fonctionnelles (performance, robustesse).
* **Lien vers le Cahier des charges :** [Cahier_des_charges](https://github.com/Eliott-web/projet_DEV2_/wiki/Cahier_des_charges)

#### Fournir le texte de la conversation réalisée avec le chatbot !

💬 **Échange avec le Chatbot**
* **Description :** Intégration de la conversation réalisée avec l'outil d'aide à la conception, utilisée pour structurer et valider les exigences du CdC.
* [Échange avec le bot](https://chatgpt.com/share/69048392-f4bc-8008-8f0f-b57c80b21770)


***


### 📐 2. Concevoir et modéliser une solution sur base d’un cahier des charges

#### 2.1 Diagrammes de classes

Pour assurer la modularité et la maintenabilité de notre jeu, nous avons conçu l'architecture suivante. Ce diagramme de classes UML détaille l'interaction entre les systèmes de rendu (GUI), la logique des entités (Mob, Pion) et la gestion des contrôles utilisateurs, offrant ainsi une vision globale de la structure du projet.

<img width="1359" height="742" alt="image" src="https://github.com/user-attachments/assets/42afff00-304e-4ffa-a184-898e0972ed4a" />

#### 2.2 EPIC / User stories
* **(+) L’application est découpée en EPIC et User Stories**.  

Nous avons structuré le développement autour des cinq EPIC suivants :

**🌟 EPIC 1 : Gestion du Plateau**  
Cet EPIC couvre toutes les interactions de base avec le plateau de jeu.
* **En tant que joueur**, je veux pouvoir **me déplacer sur l'ensemble du plateau** afin de pouvoir progresser vers la victoire.
* **En tant que joueur**, je veux **interagir avec les cases du plateau** pour recevoir ou utiliser des items.
* **En tant que joueur**, je veux **voir l'interface graphique du plateau** pour visualiser ma position et celle des autres éléments du jeu.
* **En tant que joueur**, je veux **atterrir sur une case Magasin** pour pouvoir interagir avec la boutique et dépenser mes points.
* **En tant que joueur**, je dois **disposer d'une légende des commandes** pour savoir comment naviguer et interagir avec l'interface du plateau.
* **En tant que joueur**, je veux qu'une **légende s'affiche sur la case Magasin** pour savoir comment ouvrir la boutique et l'utiliser.  

**🕹️ EPIC 2 : Gestion du Mini-Jeu**  
Cet EPIC concerne l'expérience utilisateur et les règles d'interaction pendant les mini-jeux.
* **En tant que joueur**, je veux **voir le temps restant pour le mini-jeu** afin de savoir combien de temps je dois tenir avant la fin.
* **En tant que joueur**, je veux **recevoir une notification visuelle claire** m'indiquant si j'ai gagné ou perdu le mini-jeu.
* **En tant que joueur**, je veux **disposer d'un visuel clair des mini-jeux** afin de pouvoir interagir efficacement avec eux.
* **En tant que joueur**, je veux **qu'un temps de préparation s'affiche** avant le début du mini-jeu pour avoir le temps de lire et de comprendre les commandes à utiliser.
* **En tant que joueur**, je veux **voir les entités (ex : voiture, Mob) bouger à l'écran** afin de pouvoir les contrôler ou interagir avec elles pendant le mini-jeu.  

**💰 EPIC 3 : Gestion des Scores (Points)**  
Cet EPIC se concentre sur l'affichage et l'impact des ressources du joueur.
* **En tant que joueur**, je veux **voir mon score (points/argent) affiché sur mon écran** afin de savoir si je peux acheter des items au magasin.
* **En tant que joueur**, je dois **faire attention à mon score de vie** afin de ne pas atteindre zéro et de ne pas mourir.  

**🎲 EPIC 4 : Gestion des Règles Dynamiques**  
Cet EPIC est essentiel pour l'aspect imprévisible et farfelu du jeu.
* **En tant que joueur**, je veux qu'une **règle spéciale s'active aléatoirement** afin de ne pas avoir d'effet redondant et de maintenir la surprise.
* **En tant que joueur**, je veux **avoir des règles bonus et des règles malus** afin d'avoir une difficulté variable sur le plateau.
* **En tant que joueur**, je veux qu'une **règle Score x2 pour les mini-jeux** puisse s'activer afin de gagner le double de points lors d'une réussite.
* **En tant que joueur**, je veux qu'une **règle double le lancer de dé** puisse s'activer afin d'avancer plus vite sur le plateau.  

**🎒 EPIC 5 : Gestion des Items**  
Cet EPIC détaille la façon dont le joueur interagit avec les objets collectés.
* **En tant que joueur**, je veux **pouvoir acheter un item** afin de bénéficier de son avantage ou de son effet spécifique.
* **En tant que joueur**, je veux **disposer d'un inventaire visuel** pour voir rapidement les items que je possède.
* **En tant que joueur**, je veux **voir le visuel de mes items** afin de pouvoir les identifier rapidement dans mon inventaire.
* **En tant que joueur**, je veux **pouvoir utiliser mes items** à un moment opportun afin de déclencher leur effet.

#### 2.3 Application obtenue
* **(+++) Le résultat répond au besoin (bonus : les dépasse, agréable à utiliser, joli)**.  

L'application finale est un **jeu de plateau fonctionnel et dynamique** qui répond pleinement aux besoins spécifiés et dépasse les exigences de base du projet.  

**🎮 Vue d'Ensemble de l'Application**
Le projet a été développé principalement avec une **Interface Utilisateur Graphique (GUI)** pour une expérience utilisateur riche. Une **version console** complémentaire a également été créée, servant à la fois d'alternative d'exécution simple et de plateforme facilitant les tests unitaires.  

**🎲 Mécaniques de Jeu Dépassement des Exigences**
* **Règles Aléatoires (Rejouabilité) :** Les règles du jeu sont générées de manière **aléatoire** à chaque partie. Cette mécanique renouvelle l'expérience et **évite la redondance**, assurant une forte rejouabilité. Les règles aléatoires peuvent modifier la partie en :
  * Doublant les points gagnés ou le lancer de dé (bonus).
  * Appliquant des malus (ex : réduction du temps des mini-jeux de 5 secondes).
* **Système de Score Stratégique :** Le système de score est basé sur une **monnaie unique** qui représente simultanément les **points de vie** du joueur. La partie se termine par un Game Over lorsque le score atteint zéro.
* **Magasin Dynamique :** Un magasin apparaît de manière **aléatoire** sur le plateau et permet d'acheter des objets bonus. Le fait que la monnaie soit aussi la vie oblige le joueur à faire des **choix stratégiques cruciaux** avant chaque achat.
* **Mini-Jeux Réactifs :** Les mini-jeux intégrés sont conçus pour être **rapides et faciles à comprendre**, mais exigent une **bonne réactivité** de la part du joueur.
  * Une défaite entraîne une pénalité de **3 points**.
  * Une victoire permet de gagner **5 points**.
  * Certains mini-jeux exigent d'éviter des entités à l'écran, augmentant le défi.

***


### 🐍 3. Écrire une application Python en suivant les bonnes pratiques de programmation

#### 3.1 Bonnes pratiques

* **Programmation orientée objet (POO) :** Utilisation systématique de **Classes** pour modéliser les entités principales du jeu (Score, mini-jeu, regles), garantissant l'encapsulation et la modularité.

* **Modularité (```utils```) :** Création de modules d'**Utilitaires(```utils```)** pour isoler les fonctions de service (comme la validation des données), favorisant la réutilisabilité et la clarté du code.
* **Nommage et clarté :** Application stricte de conventions de nommage claire et lisible. Tous les noms de **variables**, **de fichiers et de fonctions** sont descriptifs et sont rédigés **sans caractères spéciaux**, facilitant la lecture et la maintenance (conformément aux stan,dards **PEP 8**).

#### 3.2 IDE et Linter

* **(+) Utilisation d’un IDE avec un linter adéquatement configuré**.  

Nous avons veillé à maintenir une haute qualité de code tout au long du développement en utilisant des outils professionnels :
* **Environnements de Développement (IDE) :** Nous avons travaillé avec **VS Code** et **PyCharm**.
* **Linter :** Nous avons utilisé les fonctionnalités de *linter* par défaut à ces IDE.

#### 3.3 MVP

* **(+) Un MVP fonctionnel a été réalisé**.  

Nous avons rapidement créé un **Minimum Viable Product (MVP)** afin de valider l'architecture de base de notre plateau et de s'assurer que la structure était fonctionnelle.  

**🏗️ Validation du Modèle de Plateau**  
Le code suivant démontre l'initialisation du plateau et l'ajout d'un chemin, confirmant que les classes de base (```Plateau``` et ```Path```) sont opérationnelles :

```python
from plateau.plateau_utils import *


print("hello world")
print("test")


print("slt")
plat = makePlateau()
plat.addPath(makePath())
print(plat)
```

**🖼️ Représentation de l'Objectif Visuel**  
L'image ci-dessous représente la maquette initiale de ce que nous visions pour l'affichage en console ou graphique, validant ainsi la structure linéaire et les concepts de chemins du jeu de plateau :  

<img width="915" height="531" alt="image" src="https://github.com/user-attachments/assets/3c80b5e1-7faa-4d61-b18b-0fdf193bb9bb" />


#### 3.4 Interface console
* **(+++) Programme Python interactif avec interface en ligne de commande claire et documentée**.  

**Affichage et Structure**
* **Rendu du plateau :** Le rendu du plateau et des informations de jeu est géré par une série de commandes ```print``` successives. Chaque ```print``` est utilisé pour afficher une ligne ou une section spécifique (comme les cases du plateau), créant ainsi une visualisation en mode texte dynamique.
* **Affichage des Informations :** Le **score** et les informations essentielles sont affichés de manière cohérente dans un **coin de la console** à chaque tour de jeu.
* **Gestion des Menus :** Des **fonctions spécifiques** ont été développées pour gérer l'affichage de chaque menu (Magasin, Inventaire, etc.), permettant de basculer facilement et proprement entre les différentes vues.  

**Interaction Utilisateur**
* **Mécanisme d'Interaction :** Les interactions avec le jeu (déplacement, choix dans les menus, utilisation d'items) se font par la saisie de texte dans la console, utilisant la fonction ```input()```.  

**Adaptation des Mini-jeux**
* **Compromis Technique :** Pour les mini-jeux qui nécessitaient initialement une interface graphique complexe (comme le parking ou Super Mario), nous avons pris la décision de les **remplacer par d'autres jeux** compatibles avec l'environnement console (basés sur le temps de réaction ou des énigmes textuelles), assurant ainsi la jouabilité et le respect des contraintes techniques.


#### 3.5 Cohérence
* **(+) Le code correspond aux diagrammes de classes**.  

La modélisation initiale a servi de fondation solide pour le développement. Bien que la hiérarchie et les relations exactes définies dans les diagrammes **UML n'aient pas été strictement respectées** lors de l'implémentation finale, toutes les classes prévues dans le modèle sont bien présentes dans le code.  

Ceci garantit que la couverture fonctionnelle définie par l'UML est atteinte, malgré les ajustements d'architecture nécessaires en cours de développement.

#### 3.6 Interface GUI
* **(+++) Programme Python interactif avec interface graphique claire et ergonomique**.
Nous avons utilisé la bibliothèque **Pygame** pour développer l'interface utilisateur graphique (GUI).  

**Architecture d'Affichage (Widget Manager)**
* **Design Pattern :** Nous avons implémenté un ```WidgetManager``` (```widget_manager```) qui centralise la gestion et le rendu de tous les éléments visuels à l'écran.
* **Fonctionnement :** Dans la boucle principale du jeu, le ```widget_manager``` itère sur l'ensemble des **widgets** stockés (instances de ```ImageWidget``` ou ```TextWidget```). Il utilise ensuite leurs données de position et de taille pour effectuer le rendu des éléments à l'endroit exact prévu.
* **Affichage Dynamique :** Cette architecture permet un **affichage dynamique** et efficace, crucial notamment pour les mini-jeux où les éléments bougent rapidement.  

**Encapsulation des Entités (Sprites)**
* **La classe ```Mob``` :** Nous avons permis aux instances de la classe ```Mob``` (nos entités de jeu) de se voir assigner un ```ImageWidget```.
* **Rendu des Sprites :** En associant la position du ```Mob``` à son ```ImageWidget``` correspondant, nous garantissons que le "sprite" (l'image) suit précisément les coordonnées de l'entité dans le jeu.
* **Éléments Statiques :** Les autres éléments d'interface (arrière-plans, informations fixes) sont gérés comme des ```ImageWidget``` ou ```TextWidget``` flottants, non rattachés à des entités mobiles.

#### 3.7 Fichiers
* **(++) Manipulation de fichiers et structuration modulaire.**  

La gestion des fichiers de ce projet repose sur une architecture claire et modulaire. Cette séparation des responsabilités permet d'isoler les fonctionnalités et de faciliter l'évolution du code.

**📁 Arborescence et Organisation du Projet**  
Le projet est structuré en paquets (packages) logiques :
* **Plateau :** Regroupe la logique de génération des cases et les algorithmes de déplacement.
* **Score :** Gère la double ressource **(Argent / Vie)**. Ces fichiers sont sollicités dynamiquement pour mettre à jour l'état du joueur.
* **Règles :** Dossier critique contenant les scripts des bonus, des malus et du mode "Hard". L'appel de ces fichiers est piloté par un sélecteur aléatoire.
* **Items :** Stockage indépendant des objets bonus. Cette isolation permet d'ajouter de nouveaux items sans impacter le moteur de règles.
* **Game Managers :** Le "cerveau" du projet qui coordonne les interactions entre le plateau, les règles et le score.
* **Interface Graphique (GUI) & Main Console :** Séparation stricte entre la logique d'affichage Pygame et le mode texte.
* **Main Loop :** Contient le point d'entrée et la boucle orchestrale (Dé → Règle → Mini-jeu → Update).  

**⚙️ Logique de Manipulation**
* **Importations Dynamiques :** Les fichiers ne sont chargés qu'au moment opportun (Lazy Loading conceptuel) pour optimiser les ressources, notamment pour les règles aléatoires.
* **Séparation des préoccupations :** Chaque fichier possède une responsabilité unique. Par exemple, un fichier d'item ne gère pas l'affichage, il ne contient que ses effets.

#### 3.8 Qualité
* **(+++) Application de qualité : technique, stable, sans bug**.  

**🛠️ Stabilité et Robustesse**
L'application démontre une bonne qualité technique et une **stabilité générale**. L'utilisation des bonnes pratiques et de la POO a permis de minimiser les erreurs.

**🐛 Gestion des Bugs**
Les bugs majeurs sont absents, permettant une expérience de jeu fluide. Cependant, des **bugs mineurs et esthétiques** peuvent survenir, notamment un problème ponctuel de **superposition de texte** dans l'interface graphique (GUI) qui n'a pas pu être résolu dans les délais impartis.

***


### 4. Valider le code produit

#### 4.1 Testing
* **(++) Tests réalisés, politique de tests et code coverage**.  

Nous avons mis en place une politique de **tests unitaires** rigoureuse pour garantir la fiabilité et le bon fonctionnement de chaque composant du projet.  

**🧪 Organisation et Couverture**
* **Structure des Tests :** Les tests ont été placés dans un dossier séparé, en dehors de la structure du code source principal (```main```). Cette organisation permet de tester globalement et isolément les modules sans dépendance à la boucle principale du jeu.
* **Fonctionnalités Testées :** Nous avons ciblé la majorité des fonctionnalités clés, notamment :
  * La validation des **règles du jeu** (ex: activation des règles dynamiques).
  * La **gestion des scores** (calculs, mises à jour, validation des entrées).
  * Le bon déroulement et le résultat des **mini-jeux**.
* **Test d'Intégration (Fichier ```main```) :** Un test unitaire spécifique a également été exécuté sur le fichier ```main``` pour s'assurer que le programme principal s'initialise et s'exécute correctement.  

**🛡️ Validation**
Cette politique de tests a permis de valider l'exactitude des différentes fonctionnalités du jeu et d'assurer une **bonne couverture du code**, confirmant la robustesse de la solution développée.

***


### 🚀 5. Comprendre et participer à l’organisation d’un projet informatique

#### 5.1 Projet
Cette section liste nos réalisations et les défis rencontrés pour chaque phase du cycle de vie du projet :

**Analyse & Planning**
* **Réalisé :** L'analyse des besoins a abouti à un **Cahier des Charges (CdC)** ambitieux, centré sur l'imprévisibilité et le rythme rapide.
* **Défis :** L'objectif s'est révélé **trop ambitieux** pour la durée impartie, notamment concernant le système de plateau.

**Design**
* **Réalisé :** Modélisation UML et architecture bien définies (POO) pour les modules clés (Score, Dés, Mini-jeux).

**Développement**
* **Réalisé :** Création d'un moteur de jeu fonctionnel avec **deux mini-jeux** jouables, un **affichage de plateau** initial, des **règles dynamiques** opérationnelles et un système d'**items**.
* **Défis :**
  * **Problèmes d'importation :** Nous avons rencontré des difficultés techniques liées à la **gestion des chemins d'importation** entre les différents modules Python.
  * **Adaptation Console :** Nous avons dû **concevoir des mini-jeux différents** (et plus simples) que ceux initialement prévus pour une interface graphique (GUI), afin de garantir la jouabilité en mode console.
  * **Fonctionnalités non implémentées :** Nous n'avons pas eu le temps de développer la fonctionnalité de **chemins multiples** sur le plateau ni d'ajouter les **skins pour les pions**.

**Testing**
* **Réalisé :** Tests de validation réalisés pour les modules principaux (Score, Mini-jeux).

**Maintenance & Améliorations Futures**
* **Défis Actuels (Maintenance) :** Des problèmes de **nommage de fichiers** (ex: utilisation de majuscules et de caractères spécifiques dans les noms de règles) ont pu rendre la lecture et la maintenance du code plus complexes que prévu.
* **Axes d'Amélioration :** Nous souhaitons implémenter les fonctionnalités suivantes pour améliorer le projet :
  * Ajouter une **IA qui se moque du joueur** pour renforcer l'aspect farfelu.
  * Développer **plus de règles** pour les mini-jeux existants et créer de nouveaux jeux encore plus décalés.
  * Corriger les problèmes de nommage pour faciliter la **maintenance à long terme**.

**Évaluation**
* **Bilan :** Malgré un objectif initial très ambitieux qui n'a pas pu être atteint dans son intégralité (notamment le système multi-chemin), nous sommes satisfaits. Nous avons réussi à livrer un socle fonctionnel et ludique, comprenant **deux mini-jeux, un affichage de plateau, des règles dynamiques et des items**, tout en développant une solution robuste et modulaire en Python.

***

_Dernière mise à jour : [09-11-2025]_