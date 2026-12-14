# TP6 — Données de départ

Cas fictif, exercice pédagogique. Les chiffres sont fictifs.

## Le message d'Odile Grain

« J'ai relu le planning. Il manque les obligations, et je ne valide rien sans preuve.
L'application gardera le nom, l'adresse et les commandes de nos clients. Les clients auront un compte et un mot de passe.
Je veux une vérification de la lecture des écrans et de la navigation au clavier.
Le prestataire de paiement traite les paiements : j'exige son attestation avant l'installation en production.
Je commence ma validation quand l'information des clients, la revue de sécurité et la vérification de l'accessibilité sont finies ; il me faut 5 jours ouvrés, et rien ne s'installe en production avant ma validation. »

Odile ne fait pas partie de l'équipe projet : sa validation est un délai de validation externe au projet.

## Les chiffrages de l'équipe

Chaque travail finit avant la validation d'Odile.

| id | travail | charge | ressource | affectation | apres |
|---|---|---|---|---|---|
| C1 | Information des clients sur leurs données | 2 | Analyste | 50 % | T2 Maquettes des écrans |
| C2 | Revue de sécurité | 2 | Développeur 1 | 100 % | T5 Intégration du paiement |
| C3 | Vérification de l'accessibilité | 1 | Testeuse | 75 % | T4 Écran de commande |

Durée d'un travail = charge ÷ affectation, arrondie au jour supérieur.

Taux journalier (fictif) : 500 € par jour-personne. Coût = somme de la colonne charge (C1 à C3) × 500 € ; la validation d'Odile est un délai : elle n'ajoute aucun jour-personne.

## La baseline (corrigé du TP5)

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
| T9 | Installation en production | 2 j | 08/02/2027 | 09/02/2027 |
| T10 | Formation de l'équipe de l'entrepôt | 4 j | 10/02/2027 | 15/02/2027 |
| PROV | Provision | 9 j | 16/02/2027 | 26/02/2027 |
| J4 | Mise en service | jalon | 01/03/2027 | 01/03/2027 |

Provision : 9 jours, avant la mise en service. Comité de pilotage : Thomas, Nadège Moulin, Odile Grain.

## Le planning de départ

Votre planning.gan, à la racine de votre dépôt : corrigez-le d'abord d'après le débrief du TP précédent, puis continuez-le. Commit « TP6 » à la fin du TP.

## Bonus : la demande de Léo

« On ajoute des recommandations de cafés d'après l'historique des commandes ? 2 jours, pas plus. »

Chiffrage de l'équipe :

| id | travail | charge | ressource | affectation | apres | avant |
|---|---|---|---|---|---|---|
| C5 | Recommandations de cafés | 8 | Développeuse 2 | 80 % | T7 Mails de confirmation et historique | T8 Recette |

Partez du planning.gan de votre TP6.2, validation d'Odile en 10 jours comprise. Travaillez dans une copie : l'ajout de Léo n'entre pas dans le planning rendu. La durée et le coût se calculent comme pour C1 à C3 (règles ci-dessus). Ne tenez pas compte des absences du TP4 pour ce bonus.

Donnez la durée et les dates de C5, le retard sur la mise en service, la provision restante et le coût, puis votre réponse à Léo : refus, ou acceptation chiffrée. Réponse dans TP6/rendu.md, section « Bonus ».
