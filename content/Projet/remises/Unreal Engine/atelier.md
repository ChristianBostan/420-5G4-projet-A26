+++
title = "Atelier Unreal Engine"
weight = 3
+++

## Atelier Unreal Engine – Robot et collecte de pièces

## Objectif de l'atelier

Dans cet atelier, vous devez créer un petit jeu avec Unreal Engine 5.

Le joueur doit collecter 20 pièces pendant qu'il évite un ennemi qui le poursuit.


## Préparation du niveau

Créez un niveau dans lequel le joueur peut se déplacer librement.

- Ajoutez une lumière sur le personnage principal.
- Ajoutez un robot dans le niveau.
- Faites en sorte que le robot suive le joueur.

### Étape 1 : Ouvrir le niveau

1. Dans le Content Browser, ouvrez `Content/ThirdPerson/Lvl_ThirdPerson`.
2. Cliquez sur **Play** pour vérifier que le personnage se déplace (**W A S D**, souris, **Espace**).
3. Appuyez sur **Échap** pour revenir à l'éditeur.

### Étape 2 : Ajouter une lumière sur le personnage

1. Ouvrez `BP_ThirdPersonCharacter`.
2. Dans **Components**, sélectionnez **FollowCamera**, puis cliquez sur **+ Add → Spot Light**. La lumière devient enfant de la caméra et suivra donc le regard du joueur.
3. Dans Details, réglez :
   - **Location** : 0 / 0 / 0
   - **Intensity** : 5000
   - **Outer Cone Angle** : 30
4. **Compile**, **Save**, puis testez avec **Play**.

> [!info]
> Pour mieux voir l'effet, baissez la lumière du niveau : dans l'**Outliner**, sélectionnez **DirectionalLight** et diminuez son **Intensity**.

### Étape 3 : Créer le robot

1. Dans le Content Browser : **clic droit → New Folder** → `Enemy`.
2. Dans ce dossier : **clic droit → Blueprint Class → Character**. Nommez-le `BP_Enemy` et ouvrez-le.
3. Sélectionnez le component **Mesh (CharacterMesh0)** et réglez :
   - **Skeletal Mesh Asset** : `SKM_Manny_Simple`
   - **Location** : Z = -90
   - **Rotation** : Z = -90
   - **Anim Class** : `ABP_Unarmed`
4. Facultatif : dans **Materials**, choisissez un matériau d'une autre couleur pour distinguer le robot du joueur.

### Étape 4 : Activer l'intelligence artificielle

1. Cliquez sur **Class Defaults** dans la barre du haut. Dans la section **Pawn** :
   - **Auto Possess AI** : `Placed in World or Spawned`
   - **AI Controller Class** : `AIController`
   - **Use Controller Rotation Yaw** : décoché
2. Sélectionnez le component **Character Movement** :
   - **Max Walk Speed** : 300 (plus lent que le joueur)
   - **Orient Rotation to Movement** : coché

### Étape 5 : Faire suivre le joueur

Dans l'**Event Graph** de `BP_Enemy` :

1. Depuis **Event BeginPlay**, ajoutez **Set Timer by Event** :
   - **Time** : 0.5
   - **Looping** : coché
2. Depuis la broche rouge **Event** du timer, ajoutez **Add Custom Event** et nommez-le `SuivreJoueur`.
3. Depuis **SuivreJoueur**, ajoutez **AI MoveTo** :
   - **Pawn** : `Get a reference to self`
   - **Target Actor** : `Get Player Character`
   - **Acceptance Radius** : 50

```text
[Event BeginPlay] ──► [Set Timer by Event (0.5 s, Looping)]
                              ▲ Event
[SuivreJoueur] ──► [AI MoveTo]
                     ├ Pawn = Self
                     └ Target Actor = Get Player Character
```

Toutes les 0,5 seconde, le robot recalcule son chemin vers le joueur.

### Étape 6 : Ajouter la zone de navigation

Sans zone de navigation (*NavMesh*), l'IA ne sait pas où elle peut marcher.

1. Dans la barre d'outils, cliquez sur **Quick Add (+) → Volumes → Nav Mesh Bounds Volume**.
2. Agrandissez le volume (**Brush Settings** : X = 5000, Y = 5000, Z = 500) pour qu'il couvre tout le sol.
3. Appuyez sur **P** dans le Viewport : les zones praticables deviennent **vertes**.
4. Glissez `BP_Enemy` dans le niveau, sur une zone verte, puis testez avec **Play**.

| Problème | Solution |
| --- | --- |
| Le robot ne bouge pas | Vérifiez la zone verte (**P**) et **Auto Possess AI**. |
| Il glisse sans bouger les jambes | Vérifiez l'**Anim Class** du Mesh. |
| Il marche de côté | Vérifiez la **Rotation Z = -90** du Mesh. |

## Système de collecte des pièces

Créez un système permettant au joueur de ramasser des pièces lorsqu'il entre en contact avec elles.

- Créez un Blueprint représentant une pièce.
- Détectez lorsqu'une pièce entre en contact avec le joueur.
- Faites disparaître la pièce après sa collecte.
- Ajoutez un compteur permettant de connaître le nombre de pièces ramassées.
- Faites en sorte que le compteur augmente à chaque collecte.

### Étape 7 : Créer le matériau doré

1. Créez un dossier `Coin`. Dans ce dossier : **clic droit → Material**, nommez-le `M_Gold` et ouvrez-le.
2. Maintenez **3** et cliquez dans le graphe pour créer une couleur. Choisissez un jaune doré (R = 1, G = 0.7, B = 0) et reliez-la à **Base Color**.
3. Maintenez **1** et cliquez pour créer une valeur. Mettez **1** et reliez-la à **Metallic**.
4. Créez une deuxième valeur à **0.3** et reliez-la à **Roughness**.
5. **Save**.

### Étape 8 : Créer le Blueprint de la pièce

1. Dans `Coin` : **clic droit → Blueprint Class → Actor**. Nommez-le `BP_Coin`.
2. **+ Add → Static Mesh**, nommé `CoinMesh` :
   - **Static Mesh** : `Cylinder` (cochez **Show Engine Content** dans les options de la liste au besoin)
   - **Scale** : 0.5 / 0.5 / 0.1
   - **Rotation** : X = 90
   - **Materials** : `M_Gold`
   - **Collision Presets** : `NoCollision`
3. **+ Add → Sphere Collision**. Vérifiez qu'elle est attachée à **DefaultSceneRoot** et non à `CoinMesh` :
   - **Sphere Radius** : 50
   - **Scale** : 1 / 1 / 1
   - **Collision Presets** : `OverlapAllDynamic`
4. **+ Add → Rotating Movement**, avec **Rotation Rate** Z = 180, pour que la pièce tourne.

### Étape 9 : Créer le compteur

1. Ouvrez `BP_ThirdPersonCharacter`.
2. Dans **My Blueprint**, cliquez sur **+** à côté de **Variables**. Nommez la variable `Coins`, type **Integer**.
3. **Compile** et **Save**. La valeur par défaut est 0.

### Étape 10 : Ramasser la pièce

Dans l'**Event Graph** de `BP_Coin` :

1. Sélectionnez **Sphere**, puis dans Details → **Events**, cliquez sur **+** à côté de **On Component Begin Overlap**.
2. Depuis **Other Actor**, ajoutez **Cast To BP_ThirdPersonCharacter**.
3. Depuis **As BP Third Person Character**, ajoutez **Get Coins**, puis un nœud **+** (Add) avec la valeur **1**.
4. Depuis **As BP Third Person Character**, ajoutez **Set Coins** et reliez le résultat de l'addition à son entrée **Coins**.
5. Après **Set Coins**, ajoutez **Destroy Actor** (Target = self).

```text
[On Component Begin Overlap] ──► [Cast To BP_ThirdPersonCharacter] ──► [Set Coins] ──► [Destroy Actor]
                                                       │                     ▲
                                                       └──► [Get Coins] ──► [+ 1]
```

> [!info]
> Un fil va toujours d'une **sortie** (à droite d'un nœud) vers une **entrée** (à gauche). Pour supprimer un fil, maintenez **Alt** et cliquez sur une de ses broches.

### Étape 11 : Placer les pièces

1. Glissez `BP_Coin` dans le niveau.
2. Pour la copier, maintenez **Alt** et déplacez la pièce avec une flèche. Placez **au moins 20 pièces**.
3. Testez avec **Play** : les pièces doivent disparaître au contact du joueur.

### Étape 12 : Afficher le compteur (HUD)

1. Dans `Coin` : **clic droit → User Interface → Widget Blueprint → User Widget**. Nommez-le `WBP_HUD`.
2. Dans la **Palette**, glissez un **Canvas Panel**, puis un **Text** à l'intérieur.
3. Placez le texte en haut à gauche, avec **Anchors** en haut à gauche et **Font Size** à 32.
4. À côté de la propriété **Text**, cliquez sur **Bind → Create Binding** et construisez :

```text
[GetText] ──► [Cast To BP_ThirdPersonCharacter] ──► [Return Node]
                 ▲ Object                              ▲ Return Value
[Get Owning Player Pawn]   [Get Coins] ──► [Format Text "Pièces : {Coins}"]
```

> [!info]
> Utilisez **Get Owning Player Pawn** (le personnage) et non **Get Owning Player** (le contrôleur), sinon le Cast échoue.

5. Dans `BP_ThirdPersonCharacter`, affichez le HUD au démarrage :

```text
[Event BeginPlay] ──► [Create Widget (Class = WBP_HUD)] ──► [Add to Viewport]
                          ▲ Owning Player
                 [Get Player Controller]
```

6. Testez : « Pièces : 0 » s'affiche et augmente à chaque pièce.

## Système de défaite

Le joueur doit perdre lorsqu'il entre en contact avec l'ennemi.

- Détectez le contact entre le joueur et l'ennemi.
- Créez un écran Game Over.
- Ajoutez un bouton permettant de recommencer la partie.

### Étape 13 : Créer l'écran Game Over

1. Créez un dossier `UI`. Dans ce dossier, créez un **Widget Blueprint** nommé `WBP_GameOver`.
2. Dans le **Designer**, ajoutez un **Canvas Panel**, puis :
   - une **Image** qui couvre tout l'écran (**Anchors** : plein écran, tous les **Offsets** à 0), de couleur noire avec une **Alpha** de 0.7 ;
   - un **Text** centré : `GAME OVER`, taille 72 ;
   - un **Button** centré sous le texte, avec un **Text** à l'intérieur : `Recommencer`.
3. Sélectionnez le **Button**. Dans Details → **Events**, cliquez sur **+** à côté de **On Clicked**.
4. Dans le **Graph**, construisez :

```text
[On Clicked (Button)] ──► [Open Level (by Name)]
                              ▲ Level Name
                     [Get Current Level Name]
```

Le niveau est rechargé : le joueur, les pièces et le robot reviennent à leur état de départ.

### Étape 14 : Détecter le contact avec le robot

1. Ouvrez `BP_Enemy` et ajoutez **+ Add → Sphere Collision** :
   - **Sphere Radius** : 70
   - **Collision Presets** : `OverlapAllDynamic`

> [!info]
> On ajoute une sphère parce que les capsules du joueur et du robot se **bloquent** entre elles : elles ne déclenchent pas d'événement de chevauchement (*Overlap*).

2. Sélectionnez cette **Sphere**, puis ajoutez l'événement **On Component Begin Overlap**.
3. Construisez la logique suivante :

```text
[On Component Begin Overlap (Sphere)]
    │ Other Actor
    ▼
[Cast To BP_ThirdPersonCharacter] ──► [Do Once] ──► [Create Widget (WBP_GameOver)] ──► [Add to Viewport]
                                                                                            │
    ┌───────────────────────────────────────────────────────────────────────────────────────┘
    ▼
[Set Show Mouse Cursor (true)] ──► [Set Input Mode UI Only] ──► [Set Game Paused (true)]
```

   - Pour **Create Widget**, **Set Show Mouse Cursor** et **Set Input Mode UI Only**, branchez **Get Player Controller** sur *Owning Player*, *Target* ou *Player Controller*.
   - **Do Once** empêche l'écran de s'afficher plusieurs fois.
   - **Set Game Paused** arrête le robot et le joueur.

4. **Compile**, **Save**, puis testez : laissez le robot vous toucher. L'écran Game Over doit apparaître, et le bouton doit relancer la partie.

## Système de victoire

Le joueur doit gagner lorsqu'il réussit à collecter 20 pièces.

- Vérifiez régulièrement le nombre de pièces collectées.
- Détectez lorsque le joueur atteint 20 pièces.
- Créez un écran de victoire.
- Affichez un message de félicitations.
- Ajoutez un bouton permettant de recommencer la partie.

### Étape 15 : Créer l'écran de victoire

1. Dans le Content Browser, faites un **clic droit** sur `WBP_GameOver` → **Duplicate**. Nommez la copie `WBP_Victory`.
2. Ouvrez-la et modifiez le texte : `Félicitations ! Vous avez collecté 20 pièces !`
3. Changez la couleur du texte (par exemple en vert ou en doré).

Le bouton **Recommencer** fonctionne déjà, puisque sa logique a été copiée avec le widget.

### Étape 16 : Vérifier le nombre de pièces

La vérification se fait **à chaque collecte**. C'est le seul moment où le nombre de pièces change.

1. Ouvrez `BP_Coin`.
2. Entre **Set Coins** et **Destroy Actor**, ajoutez la vérification :

```text
[Set Coins] ──► [Branch : Coins >= 20 ?]
                   ├─(True)──► [Create Widget (WBP_Victory)] ──► [Add to Viewport]
                   │             ──► [Set Show Mouse Cursor] ──► [Set Input Mode UI Only]
                   │             ──► [Set Game Paused] ──► [Destroy Actor]
                   └─(False)─► [Destroy Actor]
```

   - Depuis la sortie **Coins** du **Set Coins**, ajoutez un nœud **>=** et entrez **20**.
   - Reliez le résultat à la condition du **Branch**.
   - Sur la sortie **True**, refaites la même chaîne qu'à l'étape 14, avec `WBP_Victory`.
   - Reliez la fin de la chaîne **True** et la sortie **False** au **Destroy Actor**.

3. **Compile**, **Save**, puis testez en collectant les 20 pièces.

> [!info]
> Pour tester plus vite, mettez temporairement la valeur du nœud **>=** à 3, puis remettez-la à 20.

## Résultat attendu

À la fin de l'atelier, vous devez avoir créé un jeu fonctionnel comprenant :

- Un personnage contrôlable.
- Un robot qui suit le joueur.
- Un système de collecte de pièces.
- Un compteur de pièces.
- Un ennemi qui peut faire perdre le joueur.
- Un écran Game Over.
- Un écran de victoire après la collecte de 20 pièces.
- Des boutons permettant de recommencer la partie.

## Pour aller plus loin

- Ajoutez un son avec **Play Sound 2D** lorsqu'une pièce est ramassée.
- Augmentez la vitesse du robot chaque fois que le joueur ramasse 5 pièces.
- Affichez le nombre de pièces restantes : `Pièces : {Coins} / 20`.