+++
title = "Notes de cours Unreal Engine"
weight = 2
+++

Notes de cours sur votre sujet.

Plan pour les notes de cours sur Unreal Engine

### 1. Introduction d'Unreal Engine

Unreal Engine est un moteur de jeu développé par Epic Games. Il permet de créer des environnements 3D avec des interactions pour son jeu. Il utilise le langage C++ pour ces outils de programation et un système de blueprints pour des fonctionnalités sans écrire de code.

Il est souvent utilisé pour des jeux vidéos mais peux aussi servir dans d'autres domaines comme le cinéma ou l'architecture

- #### Comparaison avec les compétiteurs

Unreal Engine possède plusieurs concurrents, notamment Unity et Godot.

| Moteur | Points forts |
| --- | --- |
| Unreal Engine | Graphismes avancés, outils 3D puissants et programmation avec C++ et Blueprints. |
| Unity | Polyvalence, développement 2D et 3D |
| Godot | Gratuit, open source et relativement simple à comprendre. |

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
Quand on ouvre un projet, l'éditeur d'Unreal Engine (Unreal Editor) s'affiche. Il se divise en plusieurs panneaux qui ont chacun un rôle précis.
![alt text](image.png)

Le **Viewport** est la fenêtre centrale : c'est la vue 3D du niveau. On y voit la scène, on s'y déplace et on y place les objets.

Le **Content Browser** (section en dessous) est l'explorateur de fichiers du projet. Il affiche le contenu du dossier `Content/` : niveaux, Blueprints, modèles 3D (Static Meshes), matériaux, textures et sons.

L'**Outliner** (section en haut a droite) se trouve en haut à droite. Il affiche la liste de tous les **Actors** présents dans le niveau ouvert : lumières, objets, joueur, caméras, etc.

Le panneau **Details** (sous Outliner) affiche les **propriétés de l'Actor sélectionné**. C'est là qu'on modifie ses paramètres.

Les outils de transformation (situé en haut du Viewport) permettent de **déplacer**, de **tourner** et de **redimensionner** les Actors dans le Viewport. Ils se trouvent en haut à droite du Viewport.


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
Dans Unreal Engine, on programme avec les **Blueprints** : des **nœuds** reliés par des fils. Les fils blancs indiquent l'ordre d'exécution et les fils de couleur transportent des valeurs. Tout commence par un **événement** (nœud rouge), comme `Event BeginPlay` (au démarrage) ou `Event Tick` (à chaque image).

### 6.1 Les entrées du joueur (User Inputs)

Le système **Enhanced Input** sépare l'**action** du joueur de la **touche** qui la déclenche. Il repose sur deux éléments :

| Élément | Rôle | Exemple |
| --- | --- | --- |
| **Input Action** (`IA_`) | Représente une action du joueur | `IA_Jump`, `IA_Move` |
| **Input Mapping Context** (`IMC_`) | Associe les actions aux touches | `IA_Jump` → Espace |

Grâce à cette séparation, on peut changer les touches ou ajouter une manette sans modifier le code. Une Input Action peut produire différents types de valeurs : un **booléen** (appuyé ou non), un **axe 1D** (gâchette) ou un **axe 2D** (déplacement, souris).

Dans un Blueprint, chaque Input Action devient un événement avec plusieurs sorties :

| Sortie | Moment |
| --- | --- |
| **Started** | Au moment où la touche est enfoncée |
| **Triggered** | Tant que l'action est active |
| **Completed** | Au moment où la touche est relâchée |

> [!info]
> Pour qu'un Mapping Context fonctionne, il doit être ajouté au joueur avec le nœud **Add Mapping Context**, dans `Event BeginPlay`.

### 6.2 Interactions avec le personnage

Unreal distingue plusieurs classes pour représenter ce que le joueur contrôle :

| Classe | Rôle |
| --- | --- |
| **Pawn** | Tout Actor qui peut être contrôlé (véhicule, caméra, personnage) |
| **Character** | Pawn spécialisé qui peut marcher, sauter et tomber |
| **Player Controller** | Représente le joueur et reçoit ses entrées |

Le Player Controller **possède** (*possess*) un Pawn et lui transmet les commandes. Un Character contient généralement une **Capsule Component** (collision), un **Mesh** (modèle animé), une **caméra** et un **Character Movement Component**. Ce dernier gère la vitesse (**Max Walk Speed**), le saut (**Jump Z Velocity**) et la gravité (**Gravity Scale**).

### 6.3 Utiliser les collisions

Chaque objet réagit aux autres selon trois réponses possibles :

| Réponse | Effet |
| --- | --- |
| **Block** | Les objets se bloquent |
| **Overlap** | Les objets se traversent, mais le contact est détecté |
| **Ignore** | Aucune réaction |

Les **Collision Presets** regroupent ces réponses : **BlockAll** (objet solide), **OverlapAllDynamic** (zone de détection), **NoCollision** (décor). Les formes de collision les plus courantes sont **Box**, **Sphere** et **Capsule**, plus simples à calculer que le modèle 3D lui-même.

> [!info]
> Pour qu'un objet détecte un contact de type Overlap, l'option **Generate Overlap Events** doit être cochée.

### 6.4 Détecter les interactions avec les objets

Unreal offre plusieurs façons de détecter qu'un joueur interagit avec un objet :

| Méthode | Fonctionnement |
| --- | --- |
| **Overlap Events** | `On Component Begin Overlap` / `End Overlap` : le joueur entre dans une zone ou en sort. |
| **Hit Events** | `Event Hit` : deux objets solides se percutent. |
| **Line Trace** | Un rayon invisible lancé depuis la caméra détecte l'objet visé. |

Lorsqu'un événement se déclenche, on doit vérifier **quel objet** a causé le contact. Le nœud **Cast To** vérifie si un objet est d'un type précis :

```text
[ On Component Begin Overlap ]
        ▼ Other Actor
[ Cast To <Classe du joueur> ] ── succès : c'est le joueur / échec : autre objet
```

> [!info]
> Les **Blueprint Interfaces** permettent à plusieurs types d'objets de répondre à un même message (ex. : `Interagir`), sans multiplier les Cast To.

### 6.5 Créer un système de points

Un système de points repose sur une **variable** et sur des **fonctions** qui la modifient.

Le choix de l'emplacement de la variable est important :

| Classe | Utilisation |
| --- | --- |
| **Character** | Valeurs propres au personnage |
| **Player State** | Score d'un joueur, conservé même si le personnage est détruit |
| **Game Mode** | Règles de la partie |
| **Game Instance** | Données conservées entre les niveaux |

Plutôt que de modifier la variable directement partout, on crée une **fonction** qui centralise la logique :

```text
[ AjouterPoints (Valeur) ] ──► [ Set Points = Points + Valeur ]
```

### 6.6 Afficher des informations (HUD)

Le **HUD** affiche des informations par-dessus le jeu (points, vie, temps). On le crée avec **UMG** (*Unreal Motion Graphics*), à l'aide d'un **Widget Blueprint**. Celui-ci comporte deux parties :
- **Designer** : on y place visuellement les éléments (Canvas Panel, Text, Image, Progress Bar).
- **Graph** : on y programme leur comportement.

Pour afficher un widget, on le crée puis on l'ajoute à l'écran :

```text
[ Event BeginPlay ] ──► [ Create Widget ] ──► [ Add to Viewport ]
```

Il existe deux façons de mettre à jour l'affichage :

| Méthode | Fonctionnement |
| --- | --- |
| **Binding** | Le widget lit la valeur à chaque image. Simple, mais moins performant. |
| **Mise à jour par événement** | Le texte est modifié seulement quand la valeur change. Plus efficace. |
