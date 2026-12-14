# TP3 — Estimation, risques et affectations

Remplacez chaque TODO par votre réponse. Gardez les titres et les en-têtes de tableau tels quels : la correction s'appuie dessus.

## TP3.1 Estimer

E = (O + 4M + P) ÷ 6, en jours-personne. Quand P dépasse le double de O, écrivez une hypothèse en une phrase. Sinon, écrivez « — ».

*Exemple résolu (site de mangues de la démonstration) : pour « Panier, commande et stocks », O vaut 7, M vaut 9 et P vaut 17, donc E vaut 10. P dépasse le double de O, d'où l'hypothèse : le calcul des frais de livraison selon le poids est encore flou.*

| id | tache | O | M | P | E | hypothese |
|---|---|---|---|---|---|---|
| T1 | Cahier des charges | 4 | 5 | 6 | 5 | — |
| T2 | Maquettes des écrans | 3 | 4 | 5 | 4 | — |
| T3 | Modèle des données | 2 | 3 | 4 | 3 | — |
| T4 | Écran de commande | 6 | 8 | 10 | 8 | — |
| T5 | Intégration du paiement | 3 | 5 | 13 | 6 | La documentation du prestataire est encore attendue. |
| T6 | Envoi des commandes à l'entrepôt | 3 | 4 | 5 | 4 | — |
| T7 | Mails de confirmation et historique | 2 | 3 | 10 | 4 | Thomas doit encore valider le format des mails. |
| T8 | Recette | 4 | 5 | 12 | 6 | Le nombre d’anomalies à corriger pendant la recette est inconnu. |
| T9 | Installation en production | 1 | 2 | 3 | 2 | La configuration de la production peut prendre plus de temps que prévu. |
| T10 | Formation de l'équipe de l'entrepôt | 1 | 2 | 3 | 2 | Plusieurs créneaux peuvent être nécessaires pour former toute l’équipe. |
| PROV | provision |  |  |  | 9 |  |


## TP3.2 Risques et provision

| id | risque | probabilite | impact | criticite | parade | responsable |
|---|---|---|---|---|---|---|
| R1 | Documentation du paiement reçue en retard. | 3 | 3 | 9 | Demander la documentation et les accès de test dès le choix du prestataire. | Développeur 1 |
| R2 | Validation tardive du format des mails. | 2 | 2 | 4 | Faire valider un exemple de mail par Thomas avant le développement. | Développeuse 2 |
| R3 | Anomalies bloquantes en recette. | 2 | 3 | 6 | Tester les parcours critiques avant la recette. | Testeuse |

La provision est la ligne PROV du tableau « Estimation » : un tiers de la somme des P − E, arrondi au jour. On ne gonfle aucune tâche.

Probabilité et impact : 1 faible, 2 moyen, 3 fort.


## TP3.3 Affectations

Dans planning.gan, donnez à chaque tâche une personne du cas et sa part du temps (entre 0 et 100 %). Saisissez aussi la durée de chaque tâche (E ÷ affectation, en jours ouvrés), et ajoutez la tâche « PROV Provision » dans le lot Mise en service.


La durée double à charge constante. T2 passe de 4 jours ouvrés à 100 % à 8 jours à 50 %.

## Bonus

**B1.** Les durées optimistes totalisent 29 jours-personne, contre 44 avec la méthode à trois points. Le paiement peut prendre 13 jours-personne alors que son estimation optimiste est de 3 jours-personne.

**B2.** Coûts à 500 € par jour-personne.

| Lot | Coût |
|---|---:|
| Cadrage | 2 500 € |
| Conception | 3 500 € |
| Réalisation | 11 000 € |
| Recette | 3 000 € |
| Mise en service | 2 000 € |
| **Total** | **22 000 €** |
