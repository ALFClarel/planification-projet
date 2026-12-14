# TP3 — Données de départ

Cas fictif, exercice pédagogique. Les chiffres sont fictifs.

## Le message de Thomas

« Combien de temps pour chaque tâche, et qui la fait ? »

## Les estimations de l'équipe (jours-personne) et qui fait quoi

Affectation : la part du temps de la personne donnée à la tâche.

| id | tache | O | M | P | ressource | affectation | remarque de l'équipe |
|---|---|---|---|---|---|---|---|
| T1 | Cahier des charges | 4 | 5 | 6 | Analyste | 100 % |  |
| T2 | Maquettes des écrans | 3 | 4 | 5 | Analyste | 50 % |  |
| T3 | Modèle des données | 2 | 3 | 4 | Développeur 1 | 50 % |  |
| T4 | Écran de commande | 6 | 8 | 10 | Développeuse 2 | 80 % |  |
| T5 | Intégration du paiement | 3 | 5 | — | Développeur 1 | 100 % |  |
| T6 | Envoi des commandes à l'entrepôt | 3 | 4 | 5 | Développeur 1 | 100 % |  |
| T7 | Mails de confirmation et historique | 2 | 3 | 10 | Développeuse 2 | 80 % | Format des mails pas encore validé par Thomas. |
| T8 | Recette | 4 | 5 | 12 | Testeuse | 75 % | Nombre d'anomalies inconnu. |
| T9 | Installation en production | 1 | 2 | 3 | Développeur 1 | 100 % |  |
| T10 | Formation de l'équipe de l'entrepôt | 1 | 2 | 3 | Karim Caisse | 50 % |  |

## La WBS (corrigé du TP2)

- L1 Cadrage : T1 Cahier des charges, J1 Besoins validés
- L2 Conception : T2 Maquettes des écrans, T3 Modèle des données, J2 Choix du prestataire de paiement validé
- L3 Réalisation : T4 Écran de commande, T5 Intégration du paiement, T6 Envoi des commandes à l'entrepôt, T7 Mails de confirmation et historique
- L4 Recette : T8 Recette, J3 Recette signée
- L5 Mise en service : T9 Installation en production, T10 Formation de l'équipe de l'entrepôt, J4 Mise en service

## Le planning de départ

Votre planning.gan. Avant de commencer, alignez-le sur la WBS corrigée ci-dessus : mêmes lots, mêmes noms, ids T1 à T10 et J1 à J4. Commit « TP3 » à la fin du TP.

## Le compte rendu du « dev »

> **Objet :** CR point estimation
>
> Salut,
>
> Comme promis, il manquait une valeur pour T5 Intégration du paiement dans le tableau. Mes estimations : O = 3 jours, M = 5 jours, P = 13 jours. Pourquoi un P si haut ? Documentation du prestataire pas encore reçue.
>
> Pour les autres tâches, je suis d'accord avec les valeurs du tableau. Je serai absent vendredi matin.
>
> Le « dev »
