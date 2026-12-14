# TP5 (partie 2) — Données de départ

Cas fictif, exercice pédagogique. Les chiffres sont fictifs.

Remis après le débrief de la partie 1 : ce fichier en donne le corrigé.

## Le message d'un développeur

« Certains jours, j'ai deux tâches en même temps. Je ne tiendrai pas. »

## Le calcul (corrigé de la partie 1)

| id | debut_tot | fin_tot | debut_tard | fin_tard | marge |
|---|---|---|---|---|---|
| T1 | 0 | 5 | 0 | 5 | 0 |
| J1 | 5 | 5 | 5 | 5 | 0 |
| T2 | 5 | 13 | 5 | 13 | 0 |
| T3 | 5 | 11 | 7 | 13 | 2 |
| J2 | 11 | 11 | 25 | 25 | 14 |
| T4 | 13 | 23 | 13 | 23 | 0 |
| T5 | 25 | 31 | 25 | 31 | 0 |
| T6 | 5 | 9 | 27 | 31 | 22 |
| T7 | 23 | 28 | 26 | 31 | 3 |
| T8 | 31 | 39 | 31 | 39 | 0 |
| J3 | 39 | 39 | 39 | 39 | 0 |
| T9 | 39 | 41 | 39 | 41 | 0 |
| T10 | 41 | 45 | 41 | 45 | 0 |
| PROV | 45 | 54 | 45 | 54 | 0 |
| J4 | 54 | 54 | 54 | 54 | 0 |

Chemin critique : T1 → J1 → T2 → T4 → T5 → T8 → J3 → T9 → T10 → PROV → J4 ; durée du projet : 54 jours ouvrés ; mise en service le 01/03/2027.

## Qui fait quoi, et quand (au plus tôt)

| id | tache | ressource | affectation | debut | fin |
|---|---|---|---|---|---|
| T1 | Cahier des charges | Analyste | 100 % | 07/12/2026 | 11/12/2026 |
| T2 | Maquettes des écrans | Analyste | 50 % | 14/12/2026 | 23/12/2026 |
| T3 | Modèle des données | Développeur 1 | 50 % | 14/12/2026 | 21/12/2026 |
| T4 | Écran de commande | Développeuse 2 | 80 % | 24/12/2026 | 14/01/2027 |
| T5 | Intégration du paiement | Développeur 1 | 100 % | 19/01/2027 | 26/01/2027 |
| T6 | Envoi des commandes à l'entrepôt | Développeur 1 | 100 % | 14/12/2026 | 17/12/2026 |
| T7 | Mails de confirmation et historique | Développeuse 2 | 80 % | 15/01/2027 | 21/01/2027 |
| T8 | Recette | Testeuse | 75 % | 27/01/2027 | 05/02/2027 |
| T9 | Installation en production | Développeur 1 | 100 % | 08/02/2027 | 09/02/2027 |
| T10 | Formation de l'équipe de l'entrepôt | Karim Caisse | 50 % | 10/02/2027 | 15/02/2027 |

## Le planning de départ

Votre planning.gan : vérifiez vos liens avec le corrigé ci-dessus, puis continuez-le. Commit « TP5 partie 2 » à la fin.
