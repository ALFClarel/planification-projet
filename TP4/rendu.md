# TP4 — Calendrier et capacité

Remplacez chaque TODO par votre réponse. Gardez les titres et les en-têtes de tableau tels quels : la correction s'appuie dessus.

## TP4.1 Le calendrier

Prévision pour décembre : 14 jours ouvrés.

Jours ouvrés du 07/12/2026 au 26/02/2027, mois par mois :

*Exemple résolu (site de mangues de la démonstration) : mai 2027 compte 19 jours ouvrés, soit 21 jours du lundi au vendredi moins l'Ascension et le lundi de Pentecôte.*

| periode | jours_ouvres |
|---|---|
| 12/2026 | 14 |
| 01/2027 | 20 |
| 02/2027 | 20 |
| total | 54 |

Jours non travaillés (fériés, fermeture, absences) :

- Jours fériés : 25/12/2026 et 01/01/2027.
- Fermeture : du 28/12/2026 au 01/01/2027 inclus.
- Développeur 1 : du 22/02 au 24/02/2027 inclus (3 jours ouvrés).
- Testeuse : du 08/02 au 09/02/2027 inclus (2 jours ouvrés).
- Développeuse 2 : du 15/02 au 19/02/2027 inclus (5 jours ouvrés).

Dans planning.gan, saisissez les absences dans les « Jours de congés » de chaque personne.


## TP4.2 La capacité

capacite = (jours_ouvres − absences) × affectation, en jours-personne. L'affectation est la part du temps que la personne donne au projet (TP4/donnees.md, « Les personnes »), et non sa part sur une tâche.

| ressource | periode | jours_ouvres | absences | affectation | capacite |
|---|---|---|---|---|---|
| ANA | 12/2026 | 14 | 0 | 0,5 | 7 |
| ANA | 01/2027 | 20 | 0 | 0,5 | 10 |
| ANA | 02/2027 | 20 | 0 | 0,5 | 10 |
| DEV1 | 12/2026 | 14 | 0 | 1 | 14 |
| DEV1 | 01/2027 | 20 | 0 | 1 | 20 |
| DEV1 | 02/2027 | 20 | 3 | 1 | 17 |
| DEV2 | 12/2026 | 14 | 0 | 0,8 | 11,200000000000001 |
| DEV2 | 01/2027 | 20 | 0 | 0,8 | 16 |
| DEV2 | 02/2027 | 20 | 5 | 0,8 | 12 |
| TEST | 12/2026 | 14 | 0 | 0,75 | 10,5 |
| TEST | 01/2027 | 20 | 0 | 0,75 | 15 |
| TEST | 02/2027 | 20 | 2 | 0,75 | 13,5 |
| KARIM | 12/2026 | 14 | 0 | 0,5 | 7 |
| KARIM | 01/2027 | 20 | 0 | 0,5 | 10 |
| KARIM | 02/2027 | 20 | 0 | 0,5 | 10 |

Ressource dont la capacité est inférieure à la charge du mois : ANA en décembre 2026 : 7 jours-personne disponibles pour 9 jours-personne de charge. Il manque 2 jours-personne.


## Bonus

TP4.B1 (TP4/donnees.md, section « Bonus ») : Karim a 5 jours d’absence en janvier et 5 en février. Sa capacité passe à 7,5 jours-personne dans chacun des deux mois, pour une charge de 0 en janvier et de 2 en février. Aucun nouveau déficit.

TP4.B2 (TP4/donnees.md, section « Bonus 2 ») : Avec l’inventaire du 4 janvier, il reste 19 jours ouvrés en janvier.

| Ressource | Capacité en janvier (jours-personne) |
|---|---:|
| ANA | 9,5 |
| DEV1 | 19 |
| DEV2 | 15,200000000000001 |
| TEST | 14,25 |
| KARIM | 9,5 |

Aucun nouveau déficit.
