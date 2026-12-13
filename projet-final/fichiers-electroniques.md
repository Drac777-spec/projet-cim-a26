# Partie électronique du projet final

## Schéma électrique

![Schéma électrique du projet final](../../images/schema-electrique-final.png)

Le schéma regroupe tous les composants du système sur un PCB dédié, piloté par un **Arduino Nano Every** (U1).

---

## Liste des composants électroniques

| Repère | Composant | Rôle | Fiche technique |
| :--- | :--- | :--- | :--- |
| **U1** | Arduino Nano Every | Microcontrôleur central | [Documentation Arduino](https://docs.arduino.cc/hardware/nano-every/) |
| **U2** | L293D | Pilote des trois moteurs DC des convoyeurs | [Fiche technique L293D (TI)](https://www.ti.com/lit/ds/symlink/l293d.pdf) |
| **J7** | Module HX711 + cellule de charge | Balance (mesure du poids) | Fiche technique du module HX711 |
| **J16** | Écran OLED SSD1306 | Affichage du poids, de la catégorie et du compteur | Fiche technique du contrôleur SSD1306 |
| **J8 à J13** | 3 capteurs QVL21653 coupés en deux | Détection de l'objet dans chaque bac | Fiche technique QVL21653 |
| **J1, J2, J3** | 3 servomoteurs MG90S | Aiguillage des objets vers les bacs | — |
| **J4, J5, J6** | 3 moteurs DC à engrenages MOT-205-A | Entraînement des convoyeurs | — |
| **J14** | Bornier 2 broches | Alimentation des moteurs DC | — |
| **J15** | Bornier 2 broches | Alimentation des servomoteurs | — |
| **VR1** | Potentiomètre 10 kΩ | Entrée de réglage analogique | — |
| **S1** | Bouton-poussoir | Marche / arrêt du système | — |
| **R2, R3, R4** | Résistances 10 kΩ (CMS 1206) | Résistances de rappel des signaux infrarouges | — |
| **R5, R6, R7** | Résistances 82 Ω (CMS 1206) | Limitation du courant des DEL infrarouges | — |

---

## Alimentation et tensions

Le circuit utilise trois alimentations pour séparer la logique de la puissance :

* **+5 V (logique)** : provient de la broche **VUSB (broche 12)** de l'Arduino. Elle alimente l'écran SSD1306, la balance HX711, le potentiomètre VR1, le bouton S1, les capteurs infrarouges et la partie logique du L293D (**VCC1**, broche 16).
* **Alimentation des moteurs (J14)** : bornier dédié qui alimente les trois moteurs DC et la partie puissance du L293D (**VCC2**, broche 8).
* **Alimentation des servomoteurs (J15)** : bornier dédié qui alimente les trois servomoteurs. Séparer cette alimentation évite que les appels de courant des servos perturbent l'Arduino et la balance.
* **GND** : masse commune reliée aux broches **14 et 19** de l'Arduino, aux broches GND du L293D (4, 5, 12, 13), à J14, à J15 et à tous les périphériques.

> ⚠️ Toutes les masses (Arduino, J14 et J15) doivent être reliées entre elles. Sans masse commune, les signaux de commande des servos et des moteurs ne fonctionnent pas.

---

## Table de brochage (pinout)

| Broche Arduino | Pin U1 | Composant relié | Description / Rôle |
| :--- | :---: | :--- | :--- |
| **A0 / D14** | 4 | Capteur infrarouge J10 | Signal de détection du bac 3 |
| **A1 / D15** | 5 | Capteur infrarouge J9 | Signal de détection du bac 2 |
| **A2 / D16** | 6 | Capteur infrarouge J8 | Signal de détection du bac 1 |
| **A3 / D17** | 7 | Potentiomètre VR1 (curseur) | Entrée analogique de réglage |
| **A4 / D18** | 8 | Écran SSD1306 (J16, broche 1) | **SDA** – données I2C |
| **A5 / D19** | 9 | Écran SSD1306 (J16, broche 2) | **SCL** – horloge I2C |
| **D2** | 20 | Balance HX711 (J7, A1) | Liaison de données de la balance (DT / SCK) |
| **D3** | 21 | Balance HX711 (J7, B2) | Liaison de données de la balance (DT / SCK) |
| **D5** | 23 | Servomoteur J1 (broche 3) | Signal PWM du servo 1 |
| **D6** | 24 | Servomoteur J2 (broche 3) | Signal PWM du servo 2 |
| **D9** | 27 | Servomoteur J3 (broche 3) | Signal PWM du servo 3 |
| **D10** | 28 | L293D (broche 9, 3-4EN) | Activation / vitesse (PWM) du moteur relié à la sortie 3Y |
| **D13** | 16 | Bouton S1 | Entrée marche / arrêt |
| **VUSB** | 12 | Rail +5 V | Alimentation logique |
| **GND** | 14, 19 | Masse commune | Référence 0 V |

> Le rôle exact de D2 et D3 (DT ou SCK) dépend de la déclaration faite dans le code de la balance.

---

## Détail des branchements

### Capteurs infrarouges QVL21653 (J8 à J13)

Chaque capteur QVL21653 a été **coupé en deux** pour séparer l'émetteur du récepteur. Les deux moitiés sont placées face à face de part et d'autre de l'entrée du bac : l'objet qui tombe dans le bac coupe le faisceau infrarouge.

| Bac | Moitié « émetteur » | Moitié « récepteur » | Entrée Arduino | Résistance de rappel |
| :---: | :---: | :---: | :---: | :---: |
| 1 | J8 | J11 | A2 | R4 – 10 kΩ |
| 2 | J9 | J12 | A1 | R3 – 10 kΩ |
| 3 | J10 | J13 | A0 | R2 – 10 kΩ |

* **Bloc J8 à J10** : broche A reliée au **+5 V** ; broche B reliée à l'**entrée analogique** de l'Arduino et à la masse par une **résistance de 10 kΩ**.
* **Bloc J11 à J13** : broche A reliée au **+5 V** à travers une **résistance de limitation de 82 Ω** (R5 à R7) ; broche B reliée à la **masse**.

> **Remarque :** électriquement, le côté qui porte la résistance de 10 kΩ et le signal vers l'Arduino est le phototransistor (récepteur), et le côté avec la résistance de 82 Ω est la DEL infrarouge (émetteur). Vérifier que les étiquettes « émetteur » et « récepteur » du schéma correspondent bien au câblage réel.

### Balance HX711 (J7)

| Broche J7 | Connexion |
| :---: | :--- |
| **A1** | Broche **D2** de l'Arduino |
| **A2** | **+5 V** |
| **B1** | **GND** |
| **B2** | Broche **D3** de l'Arduino |

La cellule de charge se branche sur les entrées du module HX711 (fils E+, E−, A+, A−), selon la fiche du module.

### Écran OLED SSD1306 (J16)

L'écran communique avec l'Arduino par le bus **I2C** :

| Broche J16 | Connexion |
| :---: | :--- |
| **1** | **A4** – SDA |
| **2** | **A5** – SCL |
| **7** | **+5 V** |
| **8** | **GND** |

### Potentiomètre (VR1)

* Une extrémité au **+5 V**, l'autre à la **masse**.
* Le curseur est relié à l'entrée analogique **A3**.

### Bouton-poussoir (S1)

* S1 est branché entre le **+5 V** et la broche **D13**.
* Un appui fait passer D13 à l'état haut et démarre ou arrête le système.

### Servomoteurs (J1, J2, J3)

| Servo | Broche 1 | Broche 2 | Broche 3 (signal) |
| :---: | :---: | :---: | :---: |
| **J1** | GND | + Alim. servos (J15) | **D5** |
| **J2** | GND | + Alim. servos (J15) | **D6** |
| **J3** | GND | + Alim. servos (J15) | **D9** |

> Vérifier l'ordre des fils du servomoteur avant de le brancher (généralement brun = GND, rouge = +, orange = signal).

### Moteurs DC et pilote L293D (U2, J4 à J6, J14)

Les trois moteurs DC sont commandés par le circuit **L293D** :

| Broche L293D | Nom | Connexion |
| :---: | :--- | :--- |
| 1 | 1-2EN | **+5 V** (sorties 1Y et 2Y toujours activées) |
| 2 | 1A | GND |
| 3 | 1Y | Borne B d'un moteur convoyeur |
| 4, 5, 12, 13 | GND | Masse commune |
| 6 | 2Y | Borne B d'un moteur convoyeur |
| 7 | 2A | GND |
| 8 | VCC2 | Alimentation des moteurs (J14) |
| 9 | 3-4EN | **D10** de l'Arduino |
| 10 | 3A | GND |
| 11 | 3Y | Borne B du moteur J4 |
| 16 | VCC1 | **+5 V** (logique) |

* La **borne A** de chaque moteur (J4, J5, J6) est reliée au **+** de l'alimentation des moteurs (J14, broche 1).
* La **borne B** de chaque moteur est reliée à une sortie du L293D. Lorsque la sortie est activée, elle tire la borne B à la masse et le moteur tourne.
* Les sorties 1Y et 2Y sont toujours activées (1-2EN au +5 V) : leurs convoyeurs tournent dès que le système est alimenté.
* La sortie 3Y est activée par **D10** : l'Arduino peut démarrer, arrêter ou régler la vitesse (PWM) de ce convoyeur.

---

La liste complète du matériel se trouve dans la [nomenclature (BOM)](bom-projet-final.xlsx).

---

## Précautions

* Vérifier les polarités des borniers J14 et J15 avant la mise sous tension.
* Ne pas alimenter les moteurs ou les servomoteurs par le +5 V de l'Arduino : utiliser les borniers dédiés.
* Faire la tare (mise à zéro) de la balance au démarrage, sans objet sur la plateforme.
* Si les servomoteurs vibrent ou font du bruit au repos, détacher leur signal PWM (`detach()`) une fois la position atteinte.
