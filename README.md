# Projet-cim-a26
Projet: Convoyeur Modulaire Industriel automne 2026

![Texte alternatif](images/image-final-convoyeur.png)
# Description du projet
Projet réalisé dans le cadre du cours Planification de projets(automne 2026)

Le système permet de transporter des objets sur un convoyeur, de mesurer leur poids à l'aide d'une balance, puis de les trier automatiquement dans un bac correspondant à leur catégorie.

Le système comprend :

- Un convoyeur motorisé
- Un capteur infrarouge de détection
- Une balance électronique
- Un Arduino pour le traitement des données
- Un écran pour l'affichage
- Un mécanisme de tri automatisé
# Fonctionnement
## 1-Dépôt du poids sur la balance
![Texte alternatif](images/image-depot.png)

-L'utilisateur depose un poids sur la balance 
## 2-Mesure du poids
![Texte alternatif](images/image-mesure.png)

-La balance mesure la masse de l'objet et transmet les données au microcontrôleur.
## 3-Classification de l'objet
![Texte alternatif](images/image-classification.png)

-Le microcontrôleur compare le poids mesuré aux seuils prédéfinis 
 afin de déterminer la catégorie de l'objet.
 L'objet peut être de trois categories:
 - Leger
 - Lourd
 - Erreur
## 4-Tri automatique 
![Texte alternatif](images/image-tri.png)
![Texte alternatif](images/image-tri2.png)

-Le mécanisme de tri dirige l'objet vers le bac correspondant à sa catégorie.
## 5-Préparation du prochain cycle
![Texte alternatif](images/image-initial.png)

-Le système revient à son état initial et attend l'arrivée du prochain objet.
# Auteurs 
-Khadim Dioume 

-Willam Cyr

-Djamil-Issane

-Emmanuel Djè
# Structure générale du dépôt

```text
[nom-du-projet-a26]
│
├── README.md
│   └── Présentation globale du projet
│
├── images/
│   ├── image-1.png
│   ├── image-2.png
│   └── ...
│
├── projet-original/
│   ├── documentations/
│   │   ├── fichier-explications.md
│   │   ├── fichier-montage.md
│   │   ├── BOM.xls
│   │   └── fichiers-electroniques.md
│   │
│   ├── stl-originaux/
│   │   ├── explications.md
│   │   │
│   │   ├── Accessoires/
│   │   │   ├── coin.stl
│   │   │   └── door.stl
│   │   │
│   │   └── Coils/
│   │       ├── coil5.stl
│   │       └── coil6.stl
│
└── scrum/
    ├── carnet-de-produit/
    │   ├── objectif-de-produit.md
    │   └── carnet-de-produit.md
    │       └── À jour
    │
    ├── sprint-1/
    │   ├── objectif-de-sprint.md
    │   ├── carnet-de-sprint.md
    │   ├── revue-de-sprint.md
    │   └── retro-de-sprint.md
    │
    ├── sprint-2/
    │   └── Gabarits à remplir au Sprint 2
    │
    └── sprint-3/
        └── Gabarits à remplir au Sprint 3
```

## Description des répertoires

### `README.md`

Contient la présentation générale du projet, son objectif, son fonctionnement ainsi que les informations importantes permettant de comprendre le dépôt.

### `images/`

Répertoire contenant les images utilisées dans la documentation du projet.

Exemple :

```text
images/
├── image-1.png
├── image-2.png
└── ...
```

### `projet-original/`

Contient tout le nécessaire pour **reconstruire le prototype initial**, incluant la documentation, les fichiers électroniques et les modèles 3D originaux.

#### `documentations/`

Contient les documents nécessaires à la compréhension et au montage du prototype :

- `fichier-explications.md` — Explications du prototype.
- `fichier-montage.md` — Instructions de montage.
- `BOM.xls` — Liste des composants (*Bill of Materials*).
- `fichiers-electroniques.md` — Documentation des composants électroniques.

#### `stl-originaux/`

Contient les modèles 3D originaux utilisés pour le prototype.

- `explications.md` — Explications concernant les modèles 3D.
- `Accessoires/` — Modèles des accessoires.
- `Coils/` — Modèles des bobines.

### `scrum/`

Contient toute la documentation liée à la **gestion Agile / SCRUM** du projet.

#### `carnet-de-produit/`

Contient les documents liés au produit :

- `objectif-de-produit.md` — Objectifs généraux du produit.
- `carnet-de-produit.md` — Carnet de produit maintenu à jour.

#### `sprint-1/`

Contient la planification et le bilan du **Sprint 1** :

- `objectif-de-sprint.md` — Objectif du Sprint.
- `carnet-de-sprint.md` — Travail planifié et réalisé.
- `revue-de-sprint.md` — Revue du Sprint.
- `retro-de-sprint.md` — Rétrospective du Sprint.

#### `sprint-2/`

Contient les gabarits qui seront complétés lors du **Sprint 2**.

#### `sprint-3/`

Contient les gabarits qui seront complétés lors du **Sprint 3**.

##  Démarrage rapide

### 1. Prérequis
- Carte Arduino Nano
- Arduino installé  
- Câble USB pour programmer la carte  
- (Optionnel) Bibliothèque SSD1306 pour l’écran OLED  
- (Optionnel) Librairie pour le capteur de poids / HX711

---

### 2. Cloner le projet
```bash
git clone https://github.com/Drac777-spec/projet-cim-a26.git
cd projet-cim-a26
