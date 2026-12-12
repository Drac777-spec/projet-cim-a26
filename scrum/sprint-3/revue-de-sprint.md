# Revue de sprint 3

**Période :** du 12 novembre au 8 décembre
**Démonstration :** 8 décembre, devant la classe et les professeurs
**Product Owner :** le professeur
**Scrum Master :** Khadim

## Rappel de l'objectif

Reconstituer le projet sous une forme complète, stable et fonctionnelle : un convoyeur automatisé qui détecte, pèse et trie des objets dans trois bacs (poids léger, poids lourd et hors limite), monté sur une maquette fixe et piloté par un PCB, puis le présenter lors de la démonstration finale.

## Travail réalisé

| Personne | Responsabilité | Résultat |
|----------|----------------|----------|
| Djamil | Capteurs infrarouges | Les trois capteurs sont collés sur les bacs et intégrés au système. Ils arrêtent le convoyeur concerné lorsqu'un objet est trié. |
| William | PCB | Un PCB a été conçu et intégré afin de gérer l'Arduino Nano Every, les convoyeurs, les servomoteurs, la balance, l'écran et les capteurs. |
| Khadim | Maquette | Une maquette fixe regroupe les éléments du système, qui ne bouge plus. Une plateforme imprimée en 3D accueille la balance. |
| Emmanuel | Écran | L'écran affiche le poids de l'objet pesé, son type et le nombre d'objets triés. |

## Fonctionnalités livrées

- Détection de la présence des objets sur la ligne par capteur infrarouge.
- Mesure du poids avec la balance.
- Classement de l'objet en trois catégories : poids léger, poids lourd et hors limite.
- Orientation de l'objet vers le bon bac à l'aide de deux servomoteurs.
- Arrêt automatique de chaque convoyeur lorsqu'un objet est trié, grâce aux capteurs placés sur les bacs.
- Affichage en temps réel du poids, du type d'objet et du compteur d'objets triés.
- Gestion de l'ensemble des composants par un PCB dédié.
- Maquette stable qui remplace le montage mobile des sprints précédents.

## Éléments reportés du sprint précédent

L'intégration des capteurs au système, qui n'avait pas pu être réalisée au sprint 2, a été complétée durant ce sprint.

## Démonstration

La démonstration du 8 décembre a été présentée à la classe et aux professeurs. Le système a fonctionné de bout en bout : détection, pesée, classement, tri dans le bon bac et affichage des informations.

## Éléments non terminés

Tous les éléments prévus au carnet de sprint ont été réalisés.

## Conclusion

Les objectifs du sprint ont été atteints. Le système de tri par poids est complet, stable et fonctionnel, et il a été présenté avec succès à la fin du sprint.
