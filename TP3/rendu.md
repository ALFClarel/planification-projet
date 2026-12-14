# TP3 — Estimation, risques et affectations

## TP3.1 Estimer

E = (O + 4M + P) ÷ 6, en jours-personne. Quand P dépasse le double de O, écrivez une hypothèse en une phrase. Sinon, écrivez « — ».

*Exemple résolu (site de mangues de la démonstration) : pour « Panier, commande et stocks », O vaut 7, M vaut 9 et P vaut 17, donc E vaut 10. P dépasse le double de O, d'où l'hypothèse : le calcul des frais de livraison selon le poids est encore flou.*

| id | tache | O | M | P | E | hypothese |
|---|---|---|---|---|---|---|
| T1 | Cahier des charges | 4 | 5 | 6 | 5 | — |
| T2 | Maquettes des écrans | 3 | 4 | 5 | 4 | — |
| T3 | Modèle des données | 2 | 3 | 4 | 3 | — |
| T4 | Écran de commande | 6 | 8 | 10 | 8 | — |
| T5 | Intégration du paiement | 3 | 5 | 13 | 6 | Si la documentation du prestataire tarde à arriver, la mise au point de l’intégration peut prendre plus de temps. |
| T6 | Envoi des commandes à l'entrepôt | 3 | 4 | 5 | 4 | — |
| T7 | Mails de confirmation et historique | 2 | 3 | 10 | 4 | Si Thomas valide tardivement le format des mails, leur contenu et leur présentation risquent de devoir être repris. |
| T8 | Recette | 4 | 5 | 12 | 6 | Si la recette révèle de nombreuses anomalies, les corrections et les nouveaux tests peuvent prolonger la recette. |
| T9 | Installation en production | 1 | 2 | 3 | 2 | Si l’environnement de production demande une configuration supplémentaire, l’installation peut prendre un jour de plus. |
| T10 | Formation de l'équipe de l'entrepôt | 1 | 2 | 3 | 2 | Si les équipes de l’entrepôt se relaient, il peut être nécessaire de répéter la formation sur plusieurs créneaux. |
| PROV | provision |  |  |  | 9 |  |


La charge estimée des dix tâches est de **44 jours-personne**. Pour T5, la valeur pessimiste de **13 jours-personne** vient du compte rendu du développeur.

## TP3.2 Risques et provision

| id | risque | probabilite | impact | criticite | parade | responsable |
|---|---|---|---|---|---|---|
| R1 | Documentation du prestataire de paiement reçue trop tard pour démarrer l’intégration. | 3 | 3 | 9 | Demander la documentation et les accès de test dès le choix du prestataire, puis vérifier un premier paiement en environnement de test. | Développeur 1 |
| R2 | Validation tardive du format des mails, avec reprise des modèles. | 2 | 2 | 4 | Faire valider par Thomas un exemple de mail avant le développement. | Développeuse 2 |
| R3 | Des anomalies nombreuses ou bloquantes prolongent la recette et retardent sa signature. | 2 | 3 | 6 | Préparer les scénarios de recette en amont et faire un premier passage sur les parcours critiques. | Testeuse |

La somme des écarts P − E est de 27 jours-personne. Un tiers donne **9 jours** de provision, saisis dans une tâche dédiée au lot Mise en service.

Probabilité et impact : 1 faible, 2 moyen, 3 fort.


## TP3.3 Affectations

À charge constante, passer de 100 % à 50 % double la durée. Par exemple, T2 demande 4 jours-personne et occupe 8 jours ouvrés à 50 %.

| id | ressource | affectation | durée (jours ouvrés) |
|---|---|---|---:|
| T1 | Analyste | 100 % | 5 |
| T2 | Analyste | 50 % | 8 |
| T3 | Développeur 1 | 50 % | 6 |
| T4 | Développeuse 2 | 80 % | 10 |
| T5 | Développeur 1 | 100 % | 6 |
| T6 | Développeur 1 | 100 % | 4 |
| T7 | Développeuse 2 | 80 % | 5 |
| T8 | Testeuse | 75 % | 8 |
| T9 | Développeur 1 | 100 % | 2 |
| T10 | Karim Caisse | 50 % | 4 |


## Bonus

**B1.** Les estimations optimistes totalisent 29 jours-personne, soit 15 de moins que les 44 jours-personne estimés par la méthode à trois points. Le paiement illustre le risque à lui seul. Il est estimé à 3 jours-personne au mieux, à 6 en moyenne pondérée et à 13 dans le scénario pessimiste.

**B2.** À 500 € par jour-personne, le coût de la charge affectée est estimé à 22 000 €. La provision calendaire est sans affectation.

| lot | charge (jours-personne) | coût estimé |
|---|---:|---:|
| L1 Cadrage | 5 | 2 500 € |
| L2 Conception | 7 | 3 500 € |
| L3 Réalisation | 22 | 11 000 € |
| L4 Recette | 6 | 3 000 € |
| L5 Mise en service | 4 | 2 000 € |
| Total | 44 | 22 000 € |
