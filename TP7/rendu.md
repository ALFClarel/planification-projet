# TP7 — Suivi et rapport d'avancement

## TP7.1 Le suivi

Date de suivi : le 15/01/2027, à la fin de la journée. Avancement = fait ÷ (fait + reste), en %, arrondi à l'unité. Écart = fin prévue − fin de la baseline, en jours ouvrés.

| id | fait | reste | avancement | ecart_baseline |
|---|---|---|---|---|
| T1 | 5 | 0 | 100 % | 0 |
| T2 | 8 | 0 | 100 % | 0 |
| T3 | 6 | 0 | 100 % | 0 |
| T4 | 11 | 3 | 79 % | +4 |
| T6 | 4 | 0 | 100 % | 0 |
| C1 | 4 | 0 | 100 % | 0 |

Pour T4 : 11 ÷ (11 + 3) × 100 = 78,57 %, soit 79 %. Les trois jours ouvrés restants après le vendredi 15/01 sont les 18, 19 et 20/01. Fin prévue : 20/01/2027 au lieu du 14/01/2027, soit +4 jours ouvrés. Les tâches terminées conservent leurs dates de référence (écart nul).

Le planning contient la baseline après comité (TP6), avec validation externe de 10 jours et provision initiale de 5 jours. L'avancement saisi est celui du tableau ; les jalons J1, J2 et J5 déjà atteints sont également à 100 %.

## TP7.2 Le rapport

### Où on en est

Thomas, au 15/01/2027, le cahier des charges, les maquettes, le modèle de données, l'envoi des commandes à l'entrepôt et l'information des clients sont terminés. L'écran de commande est à 79 %, et non à 90 % : 11 jours faits, 3 restants. Sa fin est désormais prévue le 20/01.

### Ce qui a changé

Le prestataire annonce deux semaines de retard. T5 passe de 6 à 16 jours ouvrés et, à cause du retard de T4, commence le 25/01 au lieu du 19/01. Son achèvement passe du 26/01 au 15/02. T4 et T5 sont critiques : leurs retards cumulés décalent la chaîne opérationnelle de 14 jours ouvrés. La provision initiale de 5 jours est entièrement consommée : retard net de 9 jours, mise en service prévue le 12/03 au lieu du 01/03. La recette sera signée le 26/02, la conformité validée le 04/03, l'installation aura lieu les 04–05/03 et la formation les 08–11/03.

### Les risques

La provision est nulle. Tout nouveau retard sur le chemin critique, notamment le paiement, la revue de sécurité ou la validation d'Odile, reporte la livraison. Nous devons obtenir une date fiable du prestataire, vérifier chaque semaine le reste à faire et anticiper les anomalies de recette. Aucun contrôle obligatoire ne sera supprimé.

### Décision demandée

- Option 1 (recommandée) : accepter le report au 12/03, maintenir le périmètre et les contrôles obligatoires, et suivre le prestataire chaque semaine.
- Option 2 : maintenir le 01/03 seulement si une alternative de paiement ou des ressources adaptées permettent de récupérer au moins 9 jours ouvrés sur le chemin critique ; faire chiffrer et valider ce plan avant engagement.

Je recommande l'option 1 tant qu'aucun plan de rattrapage fiable et chiffré n'est disponible.

## Bonus

### B1 — Cinq lignes pour Nadège

- Le surcoût des travaux de conformité déjà approuvés est de 2 500 €.
- Le taux journalier de référence est de 500 € par jour-personne.
- Les 10 jours supplémentaires de T5 représenteraient 5 000 € si intégralement facturés à 100 % ; un délai externe seul ne permet pas de confirmer ce coût.
- Les 4 jours ouvrés supplémentaires de T4 à 80 % représenteraient 1 600 € si effectivement travaillés et facturés à ce taux.
- Aucun budget supplémentaire de 6 600 € n'est engagé sans confirmer les charges réelles et les conditions du prestataire ; soumettre le chiffrage au comité.

### B2 — Diagramme de synthèse

![Comparaison des lots — baseline après comité et prévision au 15/01/2027](gantt.png)

Diagramme reconstruit avec les dates exactes du planning, lots repliés et baseline après comité. La ligne pointillée représente la date de livraison initiale (01/03) ; la nouvelle échéance est le 12/03.
