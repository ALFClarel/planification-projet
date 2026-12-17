# TP8 — Bilan

## TP8.1 Prévu et réel

La date prévue est celle de la baseline après comité. L'écart est calculé en jours ouvrés, date réelle moins date prévue ; un écart positif représente un retard.

| jalon | prevu | reel | ecart |
|---|---|---|---|
| J1 Besoins validés | 14/12/2026 | 14/12/2026 | 0 |
| J2 Choix du prestataire de paiement validé | 22/12/2026 | 22/12/2026 | 0 |
| J3 Recette signée | 08/02/2027 | 26/02/2027 | +14 |
| J4 Mise en service | 01/03/2027 | 12/03/2027 | +9 |

| tache | prevu | reel | ecart | type | cause |
|---|---|---|---|---|---|
| T5 Intégration du paiement | 6 | 16 | +10 | imprévu | Le prestataire a livré le module de paiement avec deux semaines de retard. |
| T4 Écran de commande | 10 | 14 | +4 | estimation | Le temps nécessaire a été sous-estimé ; au suivi, 3 jours restaient malgré les 90 % annoncés. |
| T7 Mails de confirmation et historique | 5 | 8 | +3 | estimation | Le travail nécessaire a été sous-estimé : 8 jours ont été nécessaires au lieu de 5. |
| C4 Validation de conformité par Odile | 0 | 10 | +10 | changement de périmètre | La validation de conformité externe a été ajoutée au TP6 ; elle n'existait pas dans la première baseline TP5. |

La durée de C4 est comparée à 0, conformément à l'énoncé, pour mesurer l'ajout de périmètre depuis la première baseline. Par rapport à la baseline après comité, C4 était déjà prévue à 10 jours et n'a donc pas subi d'écart de durée (sa date de fin a glissé de 14 jours à cause des dépendances).

## TP8.2 Les leçons

1. Revoir collectivement les estimations à trois valeurs (O, M, P) de l'écran de commande et des mails, documenter les incertitudes et vérifier la charge avec les développeurs avant validation du planning (chef de projet avec l'équipe). Lié aux écarts T4 et T7.
2. Collecter chaque semaine le fait et le reste à faire en jours, recalculer la fin prévisionnelle et déclencher une alerte si un retard critique consomme la provision (chef de projet et responsables des tâches). Lié à T4 et au retard de T5.
3. Vérifier dès le cadrage les obligations de conformité et obtenir du prestataire de paiement ses engagements de livraison et preuves attendues ; inscrire les jalons de contrôle et les risques correspondants dans le planning (responsable qualité et chef de projet). Lié aux écarts C4 et T5.

Action sur l'estimation (TP3) : action 1 ; action sur le suivi (TP7) : action 2.

## Bonus

TP8.B1 : le réseau réel complet dure 63 jours ouvrés, du lancement le 07/12/2026 à la mise en service le 12/03/2027, sans provision restante. Le chemin critique est T1 → J1 → T2 → T4 → T5 → C2 → C4 → J6 → T9 → T10 → J4. Il a changé par rapport au TP5 : la branche de conformité, ajoutée au TP6, commande désormais la mise en production à la place de T8 → J3. Il ne change pas par rapport au réseau validé après comité. La recette conserve 4 jours de marge ; T7, malgré +3 jours de durée, conserve 14 jours de marge et ne décale pas la date finale. Si l'on conserve strictement la structure initiale du TP5 sans les ajouts de conformité, le chemin T1 → J1 → T2 → T4 → T5 → T8 → J3 → T9 → T10 → J4 dure 59 jours ouvrés sans réserve ; c'est l'ajout de la branche de conformité qui porte le réseau réel complet à 63 jours.

TP8.B2 (planning.gan) : les tâches dont la fin réelle dépasse la baseline après comité sont colorées en rouge : T4 (+4 j), T5 (+14 j), T7 (+7 j), T8 (+14 j), C2 (+14 j), C3 (+4 j), C4 (+14 j), T9 (+14 j) et T10 (+14 j). Les jalons J3 (+14 j), J6 (+14 j) et J4 (+9 j) sont également signalés en rouge. J1, J2 et J5 restent à l'heure. La provision est consommée (0 j ; elle reste visible dans la baseline historique). Tous les travaux et jalons du réel sont à 100 %.
