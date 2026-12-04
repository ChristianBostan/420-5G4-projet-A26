+++
title = "Notes de cours Unreal Engine"
weight = 2
+++

Notes de cours sur votre sujet.

Plan pour les notes de cours sur Unreal Engine

### 1. Introduction d'Unreal Engine
- Qu'est-ce qu'Unreal Engine ?
- À quoi sert Unreal Engine / domaine où on l'utilise
- Différentes versions de Unreal Engine
- Comparaison avec les compétiteurs (Unity...)

### 2. Installation et création d'un projet
## 1. Installation de l'Epic Games Launcher et d'Unreal Engine

1. Télécharger l'Epic Games Launcher sur le site officiel : https://www.unrealengine.com/download
2. Ouvrir le Launcher et se connecter ou créer un compte Epic Games.
3. Dans le Launcher, cliquer sur l'onglet **Unreal Engine** dans le menu de gauche.
4. Aller dans l'onglet Library (Bibliothèque).
5. Télécharger la version la plus récente.
6. Cliquer sur Install, puis choisir le dossier d'installation.
7. Lorsque l'installation est terminée, lancer le moteur à partir du Launcher Epic Games.


## 2. Création d'un premier projet

1. Dans le **Project Browser**, choisir la catégorie **Games**.
2. Sélectionner le modèle **Third Person**, avec la variante **None**.
3. Configurer les options du projet (à droite) :

| Option | Choix recommandé | Explication |
| --- | --- | --- |
| **Blueprint / C++** | Blueprint | Le langage de départ du projet. On pourra ajouter du C++ plus tard. |
| **Target Platform** | Desktop | La plateforme visée : ordinateur ou mobile. |
| **Quality Preset** | Maximum | « Scalable » réduit la qualité graphique pour les ordinateurs moins puissants. |
| **Starter Content** | Coché | Ajoute des objets, des matériaux et des textures de base. |

4. Choisir l'**emplacement** du projet. Évitez les dossiers synchronisés comme OneDrive.
5. Donner un **nom** au projet, sans espaces ni accents (ex. : `MonPremierJeu`).
6. Cliquer sur **Create**.

## 3. Structure d'un projet avec blueprints

```text
MonPremierJeu/
├── MonPremierJeu.uproject
├── Config/
├── Content/
├── Saved/
├── Intermediate/
└── DerivedDataCache/
```

| Élément | Rôle |
| --- | --- |
| **.uproject** | Fichier principal du projet. Double-cliquer dessus ouvre le projet. |
| **Config/** | Paramètres du projet (fichiers `.ini`) : contrôles, graphisme, niveau de départ. |
| **Content/** | Tout le contenu du jeu : niveaux, Blueprints, modèles 3D, textures, sons. C'est ce dossier qu'on voit dans le **Content Browser** de l'éditeur. |
| **Saved/** | Sauvegardes automatiques, journaux (logs) et fichiers temporaires. |
| **Intermediate/** | Fichiers temporaires générés pendant la compilation. |
| **DerivedDataCache/** | Cache des shaders et des ressources, pour accélérer le chargement. |

### 3. Interface Unreal Engine
- Explication du Viewport
- Explication du Content Browser
- Explication du World Outliner
- Explication du Details panel
- Explication des outils de mise en forme

### 4. Concepts fondamentaux d'Unreal Engine
- Explication des Projects
- Explication des Levels et Maps
- Explication des Worlds
- Explication des Actors
- Explication des Components
- Explication des Ticks
- Explication des assets et des materials

### 5. Introduction au Blueprints
- Définition
- Différents types
- Nodes et connexions
- Évenements et variables
- Les conditions
- Les fonctions

### 6. Bases de la programation d'un jeu
- User inputs
- Interactions avec le personnage
- Utiliser les collisions
- Détecter les interactions avec les objets
- Créer un système de points
- Afficher des informations (HUD)

### 7. Création d'un premier jeu
- Créer le niveau de jeu
- Rajouter le personnage dans le niveau
- Créer des objets a interagir avec
- Interactions avec les blueprints  
- Ajouter un compteur de points
- Créer un écran de victoire
