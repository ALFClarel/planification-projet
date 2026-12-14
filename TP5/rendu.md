# TP5 — Réseau, chemin critique, surcharge et baseline

Remplacez chaque TODO par votre réponse. Gardez les titres et les en-têtes de tableau tels quels : la correction s'appuie dessus.

## Partie 1 — Réseau et chemin critique

## TP5.1 Les liens

Rien à écrire ici : tout se fait dans planning.gan. Créez les liens décrits par les phrases, avec leur type et leur décalage (colonne « Retard » de l'onglet Prédécesseurs).


## TP5.2 Le calcul à la main

Le jour 0 est le début du lundi 07/12/2026. fin = début + durée, en jours ouvrés. marge = debut_tard − debut_tot.

*Exemple résolu (site de mangues de la démonstration) : avec le jour 0 au lundi 19/04/2027, « Spécifications fonctionnelles » commence au plus tôt au jour 5 et finit au plus tôt au jour 11. Au plus tard, mêmes valeurs, donc sa marge est 0.*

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


## TP5.3 Le chemin critique

Tâches à marge nulle, dans l'ordre : T1 → J1 → T2 → T4 → T5 → T8 → J3 → T9 → T10 → PROV → J4

Durée du projet : 54 jours ouvrés.


## Partie 2 — Surcharge et baseline

## TP5.4 La surcharge

Ressource surchargée et période : Développeur 1 à 150 % du 14 au 17 décembre 2026 inclus, sur T3 (50 %) et T6 (100 %).

Tâche décalée et nombre de jours : T6, retard de 6 jours ouvrés sur le lien J1 → T6. T6 commence le 22 décembre.

Date de fin du projet : 1er mars 2027, comme avant le décalage. La surcharge disparaît.


## TP5.5 La baseline

Dans planning.gan, enregistrez un état de référence après le décalage. Ses dates sont celles du planning après l'étape 1.

La baseline enregistre le planning après le décalage. La mise en service reste au 1er mars 2027.


## Bonus

TP5.B1 (bonus.md) : T7 au plus tôt : jours 16 à 21. Au plus tard : jours 26 à 31. Marge : 10 jours ouvrés. Le chemin critique et la durée de 54 jours ouvrés restent identiques. La développeuse 2 atteint 160 % du 6 au 12 janvier 2027 (5 jours ouvrés).

TP5.B2 (bonus.md) : Renforcer l’équipe en transférant la moitié de T6 à un renfort pendant 4 jours. Le renfort représente 2 jours-personne, soit 1 000 € au tarif fictif de 500 € par jour-personne. Autre option : repousser T6 de 6 jours ouvrés. Si sa marge est nulle, la mise en service recule de 6 jours ouvrés, sans charge de travail supplémentaire. Le coût du retard reste à chiffrer.

TP5.B3 (planning.gan) : Sans retard sur J1 → T6, T3 est confiée à la développeuse 2 à 50 %. La surcharge disparaît et la mise en service reste au 1er mars 2027. Le planning final reprend le décalage de T6 et l’affectation initiale de T3.
