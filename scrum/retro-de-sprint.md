# Rétrospective du sprint 3

**Période :** du 12 novembre au 8 décembre
**Scrum Master :** Khadim

## Ce qui a bien fonctionné

- L'équipe a terminé tous les éléments prévus et a présenté un système fonctionnel le 8 décembre.
- La répartition du travail par domaine (capteurs, PCB, maquette, écran) a permis à chaque membre de progresser en parallèle.
- La maquette fixe et le PCB ont rendu le système plus stable et plus fiable que le montage des sprints précédents.
- Les capteurs, qui avaient posé problème au sprint 2, ont finalement été intégrés avec succès.
- Le recours à un technicien (Jason) pour l'impression 3D a permis d'obtenir rapidement une plateforme de pesée adaptée.

## Difficultés rencontrées

| Difficulté | Solution appliquée |
|------------|--------------------|
| Un des convoyeurs se bloquait régulièrement. | Le moteur qui l'entraîne a été légèrement desserré et la vitesse a été ajustée. |
| Les servomoteurs produisaient du bruit à cause du signal PWM. | Le bruit a été pris en compte et limité afin de ne pas perturber le fonctionnement du système. |
| L'emplacement de la balance était difficile à déterminer. | Une plateforme adaptée a été conçue et imprimée en 3D avec l'aide du technicien Jason. |
| L'intégration des capteurs avait échoué au sprint 2. | Le travail a été repris et terminé durant ce sprint. |

## Ce qui peut être amélioré

- Prévoir plus tôt les besoins en fabrication (impression 3D, PCB), car ils dépendent de ressources et de délais extérieurs à l'équipe.
- Tester les éléments mécaniques (convoyeurs, moteurs) plus tôt, avant l'intégration de l'électronique.
- Valider l'intégration de chaque composant dès le sprint où il est prévu, pour éviter de reporter du travail au sprint suivant.
- Documenter les réglages effectués (vitesse des convoyeurs, calibration de la balance, seuils de poids) afin de pouvoir les reproduire.

## Actions pour la suite

| Action | Responsable |
|--------|-------------|
| Documenter les réglages finaux du système (vitesses, seuils de poids, calibration). | Khadim |
| Conserver les fichiers de conception du PCB et du modèle 3D de la plateforme dans le dépôt. | William |
| Noter les paramètres de configuration des capteurs et du code de détection. | Djamil |
| Conserver les captures et la configuration de l'interface de l'écran. | Emmanuel |

## Conclusion

Le sprint 3 a été une réussite : malgré quelques difficultés mécaniques et électroniques, l'équipe a su les résoudre et livrer un système de tri par poids complet, présenté avec succès le 8 décembre.
