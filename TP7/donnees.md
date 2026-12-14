# TP7 — Données de départ

Cas fictif, exercice pédagogique. Les chiffres sont fictifs.

## Le message du prestataire de paiement

« Notre module de paiement aura deux semaines de retard. »

## La date de suivi

Vendredi 15/01/2027, à la fin de la journée.

## La baseline après la décision du comité (corrigé du TP6)

Le comité a accepté les ajouts de conformité, avec la validation d'Odile en 10 jours ouvrés. Provision : 5 jours.

| id | tache | duree | debut | fin |
|---|---|---|---|---|
| T1 | Cahier des charges | 5 j | 07/12/2026 | 11/12/2026 |
| J1 | Besoins validés | jalon | 14/12/2026 | 14/12/2026 |
| T2 | Maquettes des écrans | 8 j | 14/12/2026 | 23/12/2026 |
| T3 | Modèle des données | 6 j | 14/12/2026 | 21/12/2026 |
| J2 | Choix du prestataire de paiement validé | jalon | 22/12/2026 | 22/12/2026 |
| T4 | Écran de commande | 10 j | 24/12/2026 | 14/01/2027 |
| T5 | Intégration du paiement | 6 j | 19/01/2027 | 26/01/2027 |
| T6 | Envoi des commandes à l'entrepôt | 4 j | 22/12/2026 | 04/01/2027 |
| T7 | Mails de confirmation et historique | 5 j | 15/01/2027 | 21/01/2027 |
| T8 | Recette | 8 j | 27/01/2027 | 05/02/2027 |
| J3 | Recette signée | jalon | 08/02/2027 | 08/02/2027 |
| T9 | Installation en production | 2 j | 12/02/2027 | 15/02/2027 |
| T10 | Formation de l'équipe de l'entrepôt | 4 j | 16/02/2027 | 19/02/2027 |
| PROV | Provision | 5 j | 22/02/2027 | 26/02/2027 |
| J4 | Mise en service | jalon | 01/03/2027 | 01/03/2027 |
| C1 | Information des clients sur leurs données | 4 j | 24/12/2026 | 06/01/2027 |
| C2 | Revue de sécurité | 2 j | 27/01/2027 | 28/01/2027 |
| C3 | Vérification de l'accessibilité | 2 j | 15/01/2027 | 18/01/2027 |
| J5 | Attestation du prestataire de paiement reçue | jalon | 22/12/2026 | 22/12/2026 |
| C4 | Validation de conformité par Odile | 10 j | 29/01/2027 | 11/02/2027 |
| J6 | Conformité validée | jalon | 12/02/2027 | 12/02/2027 |

## La feuille de temps (jours ouvrés)

Seules les tâches commencées. Fait : jours de travail passés sur la tâche ; reste : ce que la personne annonce. Une tâche finie (reste 0) a fini à la date de la baseline.

Le « dev » annonce l'écran de commande (T4) « finie à 90 % ». L'avancement se calcule avec le fait et le reste de la feuille de temps, pas avec ce qui est annoncé.

| id | tache | fait | reste |
|---|---|---|---|
| T1 | Cahier des charges | 5 | 0 |
| T2 | Maquettes des écrans | 8 | 0 |
| T3 | Modèle des données | 6 | 0 |
| T4 | Écran de commande | 11 | 3 |
| T6 | Envoi des commandes à l'entrepôt | 4 | 0 |
| C1 | Information des clients sur leurs données | 4 | 0 |

## Le planning de départ

Votre planning.gan. Avant de commencer : le comité a accepté la demande de changement. Mettez votre planning à jour avec la baseline après comité ci-dessus (validation d'Odile en 10 jours, provision de 5 jours), puis enregistrez un nouvel état de référence. Commit « TP7 » à la fin du TP.
