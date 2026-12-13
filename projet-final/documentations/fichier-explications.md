# Explication du projet final

![Système final de tri par poids](/images/image-final-convoyeur.png)

## 1. Présentation du projet

Le projet final est la version complète, stable et fonctionnelle du convoyeur automatisé de tri par poids. Il a été présenté lors de la démonstration du 8 décembre devant la classe et les professeurs.

Par rapport au prototype original, le système final :

* utilise **trois convoyeurs** au lieu d'un seul module ;
* trie les objets dans **trois bacs** (poids léger, poids lourd et hors limite) ;
* est monté sur une **maquette fixe** qui élimine les déplacements et les vibrations ;
* est piloté par un **circuit imprimé (PCB) dédié** qui remplace le câblage sur plaque d'essai ;
* commande ses trois moteurs par un **pilote de moteurs L293D** ;
* intègre **trois capteurs infrarouges** (QVL21653 coupés en deux) placés sur les bacs pour confirmer la fin du tri ;
* affiche en temps réel le **poids**, la **catégorie** et le **compteur d'objets triés** sur un écran OLED SSD1306.

Le modèle mécanique de départ est le convoyeur modulaire de 3DTROOP, présenté ci-dessous :

| Assemblage de modules | Exemple de ligne de tri | Modules de couleurs différentes |
| :---: | :---: | :---: |
| ![Convoyeur modulaire](/images/convoyeur1.png) | ![Ligne de convoyeurs avec bacs](/images/convoyeur2.png) | ![Trois modules de convoyeur](/images/convoyeur3.png) |

[Modèle du convoyeur original (Cults3D)](https://cults3d.com/en/3d-model/various/conveyor-belts-simufab-3dtroop)

---

## 2. Schéma synoptique

Le schéma ci-dessous présente les blocs fonctionnels du système et les échanges entre eux.

```mermaid
flowchart LR
    ALIM["Alimentation<br/>+12 V / +5 V"] --> PCB
    BTN["Bouton<br/>marche / arrêt"] --> MCU
    POT["Potentiomètre<br/>10 kΩ"] --> MCU
    subgraph PCB["PCB dédié"]
        MCU["Arduino<br/>Nano Every"]
    end
    BAL["Balance<br/>cellule de charge + HX711"] --> MCU
    IR["3 capteurs infrarouges<br/>(sur les bacs)"] --> MCU
    MCU --> DRV["Pilote L293D"] --> MOT["3 moteurs DC<br/>(convoyeurs)"]
    MCU --> SERVO["3 servomoteurs<br/>(aiguillage des bacs)"]
    MCU --> ECRAN["Écran OLED SSD1306<br/>poids, catégorie, compteur"]
    MOT --> BACS["Bacs :<br/>léger / lourd / hors limite"]
    SERVO --> BACS
```

---

## 3. Fonctionnement général

Le cycle de tri se déroule en cinq étapes.

### 3.1 Dépôt de l'objet sur la balance

![Dépôt de l'objet](/images/image-depot.png)

L'utilisateur dépose l'objet sur la plateforme de pesée imprimée en 3D.

### 3.2 Mesure du poids

![Mesure du poids](/images/image-mesure.png)

La cellule de charge mesure la masse de l'objet. Le module HX711 convertit le signal et le transmet à l'Arduino, qui calcule le poids en grammes. Le poids s'affiche à l'écran.

### 3.3 Classification de l'objet

![Classification de l'objet](/images/image-classification.png)

Le microcontrôleur compare le poids mesuré aux seuils définis (voir la section 4) et détermine la catégorie de l'objet. La catégorie s'affiche à l'écran.

### 3.4 Tri automatique

![Tri vers le bac](/images/image-tri.png)
![Transport vers le bac](/images/image-tri2.png)

Les servomoteurs orientent l'objet vers le convoyeur qui mène au bac correspondant. Le convoyeur transporte l'objet jusqu'au bac. Lorsque le capteur infrarouge du bac détecte l'objet, le convoyeur s'arrête et le compteur du bac est incrémenté.

### 3.5 Retour à l'état initial

![État initial](/images/image-initial.png)

Les servomoteurs reviennent en position initiale et le système attend l'objet suivant.

---

## 4. Classification selon le poids

La plage de mesure opérationnelle est comprise entre **5 g et 50 g**.

| Catégorie | Plage de poids | Action du système |
| :--- | :--- | :--- |
| **Poids léger** | Moins de 30 g | Tri vers le bac « léger » |
| **Poids lourd** | De 30 g à 50 g | Tri vers le bac « lourd » |
| **Hors limite** | Plus de 50 g | Tri vers le bac « hors limite » et signalement de l'erreur |

---

## 5. Inventaire des composants principaux

| Composant | Rôle / Description |
| :--- | :--- |
| **Convoyeurs (×3)** | Modules imprimés en 3D qui transportent les objets de la zone de pesée jusqu'aux bacs. |
| **Moteurs DC à engrenages (×3)** | Un moteur par convoyeur. |
| **Pilote de moteurs L293D** | Commande les trois moteurs DC à partir des signaux de l'Arduino. |
| **Microcontrôleur Arduino Nano Every** | Unité centrale : lecture des capteurs, commande des moteurs, des servomoteurs et de l'écran. |
| **PCB dédié** | Regroupe toutes les connexions du système et remplace le câblage volant. |
| **Balance (cellule de charge + HX711)** | Mesure de la masse en grammes, posée sur une plateforme imprimée en 3D. |
| **Servomoteurs (×3)** | Orientent l'objet vers le bon convoyeur et le bon bac. |
| **Capteurs infrarouges QVL21653 (×3)** | Coupés en deux (émetteur d'un côté, récepteur de l'autre) et collés sur les bacs ; détectent l'arrivée de l'objet et déclenchent l'arrêt du convoyeur. |
| **Bacs (×3)** | Réception des objets triés : léger, lourd, hors limite. |
| **Écran OLED SSD1306** | Affiche le poids, la catégorie et le nombre d'objets triés par bac (liaison I2C). |
| **Potentiomètre 10 kΩ** | Entrée analogique de réglage reliée à l'Arduino. |
| **Bouton de commande** | Mise en marche et arrêt du système. |
| **Maquette fixe** | Support qui maintient en place les convoyeurs, les bacs, les servomoteurs et la balance. |

---

## 6. Détection des erreurs et sécurité

| Type d'anomalie | Cause | Action corrective / Signalisation |
| :--- | :--- | :--- |
| **Dépassement de masse** | Objet de plus de 50 g | Classement « hors limite », tri vers le bac dédié, alerte à l'écran. |
| **Objet non arrivé au bac** | Objet bloqué sur un convoyeur | Le capteur du bac ne détecte rien : le convoyeur reste en marche jusqu'à la détection, ce qui permet de repérer le blocage. |
| **Blocage d'un convoyeur** | Moteur trop serré ou courroie qui frotte | Desserrer légèrement le moteur et ajuster la vitesse (voir le [fichier de montage](fichier-montage.md)). |

---

## 7. Documents associés

* [Fichier de montage](fichier-montage.md) : guide d'assemblage étape par étape.
* [Fichiers électroniques](fichiers-electroniques.md) : alimentation, brochage et branchements.
* [Paramètres d'impression 3D](../stl-finaux/explications.md) : fichiers STL et réglages conseillés.
