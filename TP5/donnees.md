# TP5 (partie 1) — Données de départ

Cas fictif, exercice pédagogique. Les chiffres sont fictifs.

## Le message de Thomas

« Quelles tâches ne doivent surtout pas glisser ? »

## Les tâches et leurs durées (corrigé des TP3 et TP4)

Jour 0 = début du lundi 07/12/2026 ; fin = début + durée, en jours ouvrés.

| id | tache | duree |
|---|---|---|
| T1 | Cahier des charges | 5 j |
| J1 | Besoins validés | jalon |
| T2 | Maquettes des écrans | 8 j |
| T3 | Modèle des données | 6 j |
| J2 | Choix du prestataire de paiement validé | jalon |
| T4 | Écran de commande | 10 j |
| T5 | Intégration du paiement | 6 j |
| T6 | Envoi des commandes à l'entrepôt | 4 j |
| T7 | Mails de confirmation et historique | 5 j |
| T8 | Recette | 8 j |
| J3 | Recette signée | jalon |
| T9 | Installation en production | 2 j |
| T10 | Formation de l'équipe de l'entrepôt | 4 j |
| PROV | Provision | 9 j |
| J4 | Mise en service | jalon |

La mise en service (J4) est imposée le lundi 01/03/2027.

## Les liens

Chaque phrase donne un ou plusieurs liens. « commence quand … est fini » = fin → début. Un décalage se compte en jours ouvrés.

- Les maquettes commencent quand les besoins sont validés.
- Le modèle des données commence quand les besoins sont validés.
- L'envoi des commandes à l'entrepôt commence quand les besoins sont validés.
- Le choix du prestataire de paiement est validé quand le modèle des données est fini.
- L'écran de commande commence quand les maquettes et le modèle des données sont finis.
- L'intégration du paiement commence 2 jours après la fin de l'écran de commande (le prestataire ouvre l'accès de test), et pas avant le choix du prestataire.
- Les mails et l'historique commencent quand l'écran de commande est fini.
- La recette commence quand le paiement, l'envoi à l'entrepôt, les mails et l'historique sont finis.
- L'installation en production commence quand la recette est signée.
- La formation de l'équipe de l'entrepôt commence quand l'installation est finie.
- La provision commence quand la formation est finie ; la mise en service est atteinte quand la provision est finie.
- Le jalon « Besoins validés » (J1) est atteint quand la tâche « Cahier des charges » (T1) est finie.
- Le jalon « Recette signée » (J3) est atteint quand la tâche « Recette » (T8) est finie.

## Le planning de départ

Votre planning.gan, à la racine de votre dépôt : corrigez-le d'abord d'après le débrief du TP précédent, puis continuez-le. Commit « TP5 partie 1 » à la fin du TP.
