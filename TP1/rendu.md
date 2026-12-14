# TP1 — Fiche projet

Votre pari avant de commencer : la mise en service du 01/03/2027 vous semble-t-elle tenable ? Tenable à condition que le prestataire fournisse son module de paiement assez tôt pour permettre son intégration et les tests, puis la recette et la formation avant l’ouverture.

## TP1.1 Objectif et périmètre

### Objectif

Mettre en service le lundi 01/03/2027 une application web permettant aux cafés et restaurants clients de GrandArome de commander et de payer leur café en ligne, avec transmission directe des commandes à l’entrepôt.

### Inclus (repris du cas, déjà rempli)

- Commande en ligne : choix des cafés et des quantités, validation
- Paiement en ligne (module du prestataire, intégré par l'équipe)
- Transmission des commandes à l'entrepôt
- Mail de confirmation au client
- Historique des commandes du client
- Formation de l'équipe de l'entrepôt

### Hors périmètre (3 au moins)

- Application mobile à installer
- Programme de fidélité
- Vente aux particuliers
- Suivi du livreur en temps réel
- Modification du site vitrine
- Version en anglais

## TP1.2 Le triangle

Contrainte fixée par Thomas : le délai. Thomas impose le 01/03/2027 comme date de mise en service et précise qu’elle est non négociable.

Arbitrage proposé si la date ne tient pas : j’agis sur le coût. Si le développement menace la date, je soumets à Nadège une demande écrite et chiffrée pour financer un renfort temporaire sur les écrans de commande. L’équipe peut ainsi avancer en parallèle sur l’intégration du paiement et garder le temps prévu pour la recette et la formation.

## TP1.3 Livrable, activité ou jalon

*Exemple résolu (site de mangues de la démonstration) : « Spécifications validées » est un jalon.*

| element | type |
|---|---|
| Maquettes des écrans de commande | livrable |
| Interviewer trois cafés clients | activité |
| Choix du prestataire de paiement validé par Nadège | jalon |
| Guide d'utilisation pour les cafés | livrable |
| Former l'équipe de Karim | activité |
| Recette signée par Odile | jalon |
| Application installée sur le serveur de production | livrable |
| Rédiger les textes des écrans | activité |

## Bonus

### B1. Trois autres imprévus

1. **Tarifs erronés dans le catalogue.** Corriger les prix et refaire les tests de commande augmente le **coût** en jours de travail et peut retarder la recette.
2. **Panne du serveur de production avant le déploiement.** Le temps de remise en service réduit la marge disponible avant le 01/03/2027. Le **délai** est menacé et le recours à un serveur de secours peut augmenter le **coût**.
3. **Nouvelle règle interne de validation des grosses commandes.** L’ajout d’une deuxième validation élargit le **périmètre**. Il faut développer et tester ce parcours, ce qui augmente le **coût** et peut peser sur le **délai**.
