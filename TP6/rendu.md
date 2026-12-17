# TP6 — Conformité et demande de changement

## TP6.1 La liste de contrôle

| theme | concerne | raison | ajout |
|---|---|---|---|
| données personnelles | Oui | L'application conserve le nom, l'adresse et les commandes des clients. | C1 Information des clients sur leurs données |
| accessibilité | Oui | Odile demande de vérifier la lecture des écrans et la navigation au clavier. | C3 Vérification de l’accessibilité |
| paiement | Oui | Le prestataire traite les paiements ; son attestation est exigée avant la production. | J5 Attestation du prestataire de paiement reçue |
| sécurité | Oui | Les clients disposent d'un compte et d'un mot de passe ; une revue de sécurité est nécessaire. | C2 Revue de sécurité |
| délais de validation externes | Oui | Odile doit valider les trois vérifications avant toute installation en production. | C4 Validation externe d’Odile + J6 Validation d’Odile obtenue |

| id | charge (j-personne) | affectation | durée (j ouvrés) | début | fin |
|---|---:|---:|---:|---|---|
| C1 | 2 | 50 % | 4 | 24/12/2026 | 06/01/2027 |
| C2 | 2 | 100 % | 2 | 27/01/2027 | 28/01/2027 |
| C3 | 1 | 75 % | 2 | 15/01/2027 | 18/01/2027 |
| C4 | 0 | externe | 5 | 29/01/2027 | 04/02/2027 |
| J5 | 0 | — | jalon | 27/01/2027 | 27/01/2027 |
| J6 | 0 | — | jalon | 05/02/2027 | 05/02/2027 |

Liens fin-début : T2 → C1, T5 → C2, T4 → C3 ; C1, C2 et C3 → C4 → J6 → T9. J5 → T9 : l'attestation doit être reçue avant l'installation en production. Hypothèse de planification : elle est attendue à la fin de l'intégration du paiement (T5 → J5), sans charge ni délai supplémentaire chiffré. J3 → T9 reste obligatoire.

À 5 jours de validation, J6 arrive le 05/02/2027, avant J3 le 08/02/2027 ; la mise en production et la mise en service gardent donc leurs dates initiales. Provision : 9 jours.

## TP6.2 La demande de changement

### Constat

Odile exige la prise en compte des obligations de conformité et de leurs preuves : information des clients, revue de sécurité, vérification de l'accessibilité et attestation du prestataire de paiement. La validation externe conditionne l'installation en production.

Scénario de changement : la durée de validation externe passe de 5 à 10 jours ouvrés (hypothèse fondée sur la section Bonus des données du TP6 ; à confirmer lors de l'annonce de l'imprévu du formateur). Aucun jour-personne supplémentaire n'est affecté à cette validation.

### Impact

C4 démarre le 29/01/2027, se termine le 11/02/2027 et J6 est daté du 12/02/2027. La recette reste signée le 08/02/2027 ; c'est désormais J6 qui conditionne le début de T9.

| élément | baseline TP5 | TP6.1 (5 jours) | TP6.2 (10 jours) |
|---|---|---|---|
| J6 Validation d'Odile | — | 05/02/2027 | 12/02/2027 |
| T9 Installation en production | 08–09/02/2027 | 08–09/02/2027 | 12–15/02/2027 |
| T10 Formation de l'équipe de l'entrepôt | 10–15/02/2027 | 10–15/02/2027 | 16–19/02/2027 |
| Provision | 9 j | 9 j | 5 j (22–26/02/2027) |
| J4 Mise en service | 01/03/2027 | 01/03/2027 | 01/03/2027 |

- Retard brut sur le planning opérationnel : 4 jours ouvrés (5 jours de validation supplémentaires moins 1 jour de marge disponible).
- Provision restante : 9 − 4 = 5 jours ouvrés.
- Retard net sur la mise en service : 0 jour ; date maintenue au 01/03/2027.
- Charge ajoutée : C1 + C2 + C3 = 2 + 2 + 1 = 5 jours-personne.
- Coût ajouté : 5 × 500 € = 2 500 €. C4 est un délai externe ; son passage de 5 à 10 jours ne coûte aucun jour-personne supplémentaire. Les jalons ne génèrent aucune charge chiffrée.

Le coût du TP est calculé sur les charges fournies, non sur les durées calendaires arrondies. Par exemple C3 dure 2 jours ouvrés à 75 %, mais sa charge chiffrée est de 1 jour-personne.

### Décision demandée

Comité de pilotage : Thomas, Nadège Moulin et Odile Grain.

- Option 1 (recommandée) : valider les travaux de conformité et le budget supplémentaire de 2 500 €, accepter les 10 jours de validation externe et consommer 4 jours de provision. La mise en service reste fixée au 01/03/2027 et il reste 5 jours de sécurité.
- Option 2 : maintenir les 9 jours de provision en décalant la mise en service de 4 jours ouvrés au 05/03/2027, après accord du comité et révision de la date imposée. Le coût des travaux de conformité reste de 2 500 €.

Je recommande l'option 1 : elle respecte les obligations sans modifier la date de livraison et conserve encore une réserve. En aucun cas la production ne doit démarrer avant la signature de la recette, l'obtention de l'attestation et la validation d'Odile.

## Bonus

TP6.B1 (TP6/donnees.md, section « Bonus ») : C5 représente 8 jours-personne à 80 %, soit 8 ÷ 0,8 = 10 jours ouvrés, et non 2 jours. Après T7, C5 se déroule du 22/01 au 04/02/2027. T8 est décalée au 05–16/02, J3 au 17/02, T9 au 17–18/02, T10 au 19–24/02. Le retard brut est de 3 jours ouvrés supplémentaires par rapport au TP6.2 (7 jours au total par rapport à la baseline TP5). La provision passe de 5 à 2 jours (25–26/02). J4 reste le 01/03/2027 : aucun retard net. Coût supplémentaire : 8 × 500 € = 4 000 €, soit 6 500 € de surcoût cumulé avec la conformité. Je refuse l'ajout pour cette livraison : il réduit trop fortement la provision restante pour une évolution qui n'est pas obligatoire. Je propose de le chiffrer et de le planifier après la mise en service. C5 est simulé dans une copie distincte et n'est pas intégré au planning principal.

TP6.B2 (vue PERT) : à 10 jours de validation, C2, C4 et J6 sont critiques (marge totale nulle). C1, C3 et J5 ne sont pas critiques : leurs marges totales sont respectivement de 16, 8 et 12 jours ouvrés. Le chemin critique change : T1 → J1 → T2 → T4 → T5 → C2 → C4 → J6 → T9 → T10 → PROV → J4. La branche T8 → J3, critique au TP5, dispose maintenant de 4 jours de marge. Le chemin est calculé à partir du réseau de dépendances fin-début et du calendrier ouvré ; le jalon J4 reste au 01/03/2027.
