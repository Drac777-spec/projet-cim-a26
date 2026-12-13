# Montage du projet final

![Système final assemblé](../../images/image-final-convoyeur.png)

Ce guide décrit, étape par étape, l'assemblage mécanique et électronique du système final : trois convoyeurs, trois bacs, une balance, trois servomoteurs et un PCB, montés sur une maquette fixe.

---

## 1. Vue d'ensemble des composants

Le système repose sur une structure mécanique modulaire, fixée sur une maquette, et sur un ensemble d'actionneurs et de capteurs reliés à un PCB.

### Structure mécanique

* **Châssis des convoyeurs (×3)** : pièces imprimées en 3D (modèle 3DTROOP)
* **Entraînement** : rouleaux et courroie modulaire à maillons
* **Bacs (×3)** : réception des objets légers, lourds et hors limite
* **Plateforme de pesée** : support imprimé en 3D qui accueille la balance
* **Maquette fixe** : plaque de base sur laquelle tous les éléments sont fixés

### Électronique et contrôle

* **Moteurs DC à engrenages MOT-205-A (×3)** : entraînement des trois convoyeurs
* **Pilote de moteurs L293D** : commande des moteurs
* **Servomoteurs MG90S (×3)** : aiguillage des objets vers les bacs
* **Capteurs infrarouges QVL21653 (×3)** : coupés en deux, détection de l'objet dans chaque bac
* **Balance** : cellule de charge et module HX711
* **Écran OLED SSD1306** : affichage du poids, de la catégorie et du compteur
* **Arduino Nano Every** : microcontrôleur central, monté sur le PCB

---

## 2. Inventaire du matériel et visserie

| Type de composant | Spécifications / Modèle | Rôle / Utilisation |
| :--- | :--- | :--- |
| **Visserie M3,5** | M3,5 × 12 mm | Fixation des moteurs DC sur le châssis |
| **Visserie M3** | M3 × 16 mm / M3 × 6 mm | Assemblage du châssis, des supports et du capteur |
| **Visserie M2** | M2 × 8 mm | Fixation des servomoteurs |
| **Visserie M4** | M4 × 12 mm | Fixation des accessoires (barrières, butées, rampes) |
| **Microcontrôleur** | Arduino Nano Every | Unité de traitement, monté sur le PCB |
| **Pilote de moteurs** | L293D | Commande des 3 moteurs DC |
| **Capteurs** | QVL21653 (×3) | Détection dans les bacs |
| **Balance** | Cellule de charge + HX711 | Mesure du poids |
| **Écran** | OLED SSD1306 (I2C) | Interface utilisateur |

La liste complète du matériel se trouve dans la [nomenclature (BOM)](bom-projet-final.xlsx).

### Outils nécessaires

* Tournevis cruciformes (petit et moyen)
* Fer à souder et étain (PCB et connecteurs)
* Pince coupante et pince à dénuder
* Colle chaude ou adhésif double face (capteurs sur les bacs)
* Multimètre (vérification des tensions et des continuités)

---

## 3. Étapes d'assemblage mécanique

> Les étapes 3.1 à 3.5 sont à répéter **trois fois**, une fois pour chaque convoyeur.

### Étape 3.1 : Assemblage du châssis et du moteur (étapes 1 à 5)

![Assemblage étapes 1 à 5](../../images/etape1-2-3-4-5-montage-convoyeur.png)

1. Fixer le **moteur à engrenages** sur le flanc du châssis avec des vis **M3,5 × 12 mm**.
2. Fixer la traverse de liaison entre les deux flancs avec des vis **M3 × 16 mm**.
3. Glisser le **rouleau d'entraînement** sur l'axe du moteur.
4. Installer le **rouleau libre** à l'autre extrémité et le fixer avec une vis **M3 × 16 mm**.
5. Mettre en place les entretoises et les petits rouleaux de guidage.

**Contrôles à effectuer :**
* Vérifier l'alignement de l'axe du moteur avec le rouleau.
* Faire tourner le rouleau à la main : la rotation doit être fluide et sans friction.

### Étape 3.2 : Fermeture du châssis et pose de la courroie (étapes 6 à 8)

![Assemblage étapes 6 à 8](../../images/etape6-7-8-montage-convoyeur.png)

6. Poser le **second flanc** du châssis et le visser avec des vis **M3 × 16 mm**.
7. Enrouler la **courroie à maillons** autour des deux rouleaux, puis la refermer.
8. Vérifier que la courroie est tendue et qu'elle tourne sans frotter sur les flancs.

La longueur de la courroie dépend de la configuration de la ligne :

| Configuration du convoyeur | Nombre de maillons requis |
| :--- | :---: |
| **Module standard** | 38 maillons |
| **Extension de 8 cm** | + 18 maillons par section |

### Étape 3.3 : Support du capteur (étapes 9 à 12)

![Assemblage étapes 9 à 12](../../images/etape9-10-11-12-montage-convoyeur.png)

9. Fixer le capteur dans son boîtier avec une vis **M3 × 6 mm**.
10. Fermer le boîtier avec son couvercle.
11. Glisser le support sur le côté du convoyeur.
12. Vérifier que le support est bien maintenu sur le châssis.

> Dans le projet final, les capteurs QVL21653 sont placés sur les **bacs** (voir l'étape 4.3). Ce support est optionnel.

### Étape 3.4 : Servomoteur et accessoires (étapes 13 à 16)

![Assemblage étapes 13 à 16](../../images/etape13-14-15-16-montage-convoyeur.png)

13. Fixer le **micro-servomoteur** dans son support avec des vis **M2 × 8 mm**, puis visser le bras de tri sur l'axe du servo avec la vis fournie.
14. Monter le support du servomoteur sur le côté du convoyeur.
15. Installer la butée latérale.
16. Installer la rampe ou le capot de fin de ligne.

### Étape 3.5 : Accessoires optionnels (étapes 17 et 18)

![Assemblage étapes 17 et 18](../../images/etape17-18-montage-convoyeur.png)

17. Installer au besoin les **accessoires de guidage** : barrière réglable, butées, rallonge et rampe de chargement (vis **M4 × 12 mm**).
18. Fixer le **guide-câbles** sous le convoyeur pour organiser le câblage des moteurs et des capteurs.

---

## 4. Assemblage du système final

### Étape 4.1 : Préparation de la maquette

* Disposer les éléments sur la plaque de base selon l'image du système final : le convoyeur principal en haut, les deux convoyeurs de tri en dessous, les bacs au bout de chaque convoyeur et la balance à l'entrée de la ligne.
* Marquer l'emplacement de chaque élément avant de le fixer.
* Laisser assez d'espace pour le PCB, l'écran et le passage des câbles.

### Étape 4.2 : Fixation des convoyeurs et des bacs

* Fixer les **trois convoyeurs** sur la maquette pour qu'ils ne bougent plus pendant le fonctionnement.
* Placer les **trois bacs** (léger, lourd, hors limite) au bout de leur convoyeur et les fixer.
* Vérifier que les objets passent d'un convoyeur à l'autre sans accrocher.

### Étape 4.3 : Installation des capteurs infrarouges

* Couper chaque capteur **QVL21653** en deux pour séparer l'émetteur et le récepteur.
* Coller les deux moitiés **face à face** de chaque côté de l'entrée du bac, à la même hauteur.
* Vérifier que l'objet coupe bien le faisceau lorsqu'il tombe dans le bac.

### Étape 4.4 : Installation des servomoteurs d'aiguillage

* Fixer les servomoteurs aux points de jonction entre les convoyeurs.
* Régler la position de repos du bras pour qu'il ne touche pas la courroie.
* Tester chaque position (vers chaque bac) avant de serrer définitivement.

### Étape 4.5 : Montage de la balance

* Fixer la **cellule de charge** sur la **plateforme de pesée imprimée en 3D**, en respectant le sens de la flèche gravée sur la cellule.
* Installer la plateforme à l'entrée de la ligne et l'aligner avec le convoyeur principal.
* S'assurer que rien ne touche le plateau, sinon la mesure sera faussée.

### Étape 4.6 : Installation du PCB et de l'écran

* Fixer le **PCB** sur la maquette, à proximité des convoyeurs.
* Installer l'**écran SSD1306** à un endroit visible pour l'utilisateur.
* Brancher tous les éléments sur le PCB selon le [fichier électronique](fichiers-electroniques.md).
* Regrouper les câbles avec le guide-câbles et des attaches pour éviter qu'ils touchent les courroies.

---

## 5. Vérifications et réglages finaux

| Vérification | Méthode | Résultat attendu |
| :--- | :--- | :--- |
| **Alimentations** | Mesurer au multimètre le +5 V, J14 et J15 avant de brancher l'Arduino | Tensions correctes, aucun court-circuit |
| **Convoyeurs** | Mettre le système en marche à vide | Les courroies tournent sans blocage |
| **Blocage d'un convoyeur** | Si un convoyeur force ou s'arrête | Desserrer légèrement les vis du moteur et ajuster la vitesse |
| **Servomoteurs** | Tester les trois positions d'aiguillage | L'objet est orienté vers le bon bac |
| **Balance** | Faire la tare, puis peser un poids de référence | Mesure stable, égale au poids de référence |
| **Capteurs** | Faire tomber un objet dans chaque bac | Le convoyeur s'arrête et le compteur augmente |
| **Cycle complet** | Trier un objet léger, un lourd et un hors limite | Chaque objet arrive dans le bon bac |

Le fonctionnement complet du cycle est décrit dans le [fichier d'explications](fichier-explications.md).
