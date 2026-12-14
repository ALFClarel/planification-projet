# TP4 — Données de départ

Cas fictif, exercice pédagogique. Les chiffres sont fictifs.

## Le message de Thomas

« Estimations reçues. L'équipe a-t-elle vraiment le temps, avec Noël et les congés ? »

## Le calendrier

- Période : du lundi 07/12/2026 au vendredi 26/02/2027.
- Jour ouvré : du lundi au vendredi, hors jours fériés et fermeture.
- Jours fériés : 25/12/2026, 01/01/2027.
- Fermeture de GrandArome (fictif) : du 28/12/2026 au 01/01/2027.

## Les personnes et leur part du temps donnée au projet

| ressource | nom | affectation |
|---|---|---|
| ANA | Analyste | 0,5 |
| DEV1 | Développeur 1 | 1 |
| DEV2 | Développeuse 2 | 0,8 |
| TEST | Testeuse | 0,75 |
| KARIM | Karim Caisse | 0,5 |

## Les absences connues

- Développeur 1 : du 22/02/2027 au 24/02/2027 (3 jours ouvrés)
- Testeuse : du 08/02/2027 au 09/02/2027 (2 jours ouvrés)

## La charge par personne et par mois (jours-personne, planning prévu)

| ressource | periode | charge |
|---|---|---|
| ANA | 12/2026 | 9 |
| ANA | 01/2027 | 0 |
| ANA | 02/2027 | 0 |
| DEV1 | 12/2026 | 6 |
| DEV1 | 01/2027 | 7 |
| DEV1 | 02/2027 | 2 |
| DEV2 | 12/2026 | 0,8 |
| DEV2 | 01/2027 | 11,2 |
| DEV2 | 02/2027 | 0 |
| TEST | 12/2026 | 0 |
| TEST | 01/2027 | 2,25 |
| TEST | 02/2027 | 3,75 |
| KARIM | 12/2026 | 0 |
| KARIM | 01/2027 | 0 |
| KARIM | 02/2027 | 2 |

## L'estimation (corrigé du TP3)

Durée = E ÷ affectation de la tâche, en jours ouvrés.

| id | tache | E | ressource | affectation | duree |
|---|---|---|---|---|---|
| T1 | Cahier des charges | 5 | Analyste | 100 % | 5 |
| T2 | Maquettes des écrans | 4 | Analyste | 50 % | 8 |
| T3 | Modèle des données | 3 | Développeur 1 | 50 % | 6 |
| T4 | Écran de commande | 8 | Développeuse 2 | 80 % | 10 |
| T5 | Intégration du paiement | 6 | Développeur 1 | 100 % | 6 |
| T6 | Envoi des commandes à l'entrepôt | 4 | Développeur 1 | 100 % | 4 |
| T7 | Mails de confirmation et historique | 4 | Développeuse 2 | 80 % | 5 |
| T8 | Recette | 6 | Testeuse | 75 % | 8 |
| T9 | Installation en production | 2 | Développeur 1 | 100 % | 2 |
| T10 | Formation de l'équipe de l'entrepôt | 2 | Karim Caisse | 50 % | 4 |
| PROV | provision | 9 |  |  | 9 |

## Le planning de départ

Votre planning.gan, à la racine de votre dépôt : corrigez-le d'abord d'après le débrief du TP précédent, puis continuez-le. Commit « TP4 » à la fin du TP.

## Bonus : le message de Karim Caisse

« Notre fournisseur de café ferme du lundi 25/01/2027 au vendredi 05/02/2027. Je réceptionne tout le stock avant et je fais l'inventaire : je ne serai pas disponible pour le projet pendant ces deux semaines. »

Recalculez la capacité de Karim Caisse en 01/2027 et en 02/2027, avec la formule du TP4.2. Un nouveau manque de capacité apparaît-il ? Réponse dans TP4/rendu.md, section « Bonus ». Ne saisissez pas cette absence dans planning.gan.

## Bonus 2 : l'inventaire

« Le lundi 04/01/2027, GrandArome fait son inventaire annuel : toute l'équipe y participe, personne ne travaille sur le projet ce jour-là. »

Après le commit « TP4 », ajoutez ce jour non travaillé dans planning.gan. Recalculez la capacité de chaque personne en 01/2027, à partir de votre tableau du TP4.2. Un nouveau manque de capacité apparaît-il ? Réponse dans TP4/rendu.md, section « Bonus ». Puis retirez ce jour de planning.gan : le TP5 part du planning sans lui.
