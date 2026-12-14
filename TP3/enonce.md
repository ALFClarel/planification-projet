# TP3 — Estimation, risques et affectations
J2 matin, 120 min

Thomas veut savoir combien de temps prend chaque tâche, et qui la fait. L'équipe a donné trois estimations par tâche, en jours-personne.

Ouvrez TP3/donnees.md et lisez-le jusqu'au bout : le compte rendu du « dev », à la fin, sert au TP.

Votre planning.gan est en retard ou cassé ? Remplacez-le par TP3/depart.gan, le corrigé du TP précédent.

Avant de commencer, reprenez dans planning.gan la WBS corrigée de TP3/donnees.md : mêmes lots, mêmes noms, et les ids T1 à T10 et J1 à J4.

## 1. Estimer (45 min)

1. Dans le tableau « Estimation », copiez O, M et P, puis calculez E = (O + 4M + P) ÷ 6 pour chaque tâche.
2. Si P dépasse 2 × O, écrivez une hypothèse en une phrase. Sinon, écrivez « — ».

Indice : une valeur manque dans les données : demandez-la au « dev ».

Attendu : une ligne par tâche + la ligne PROV ; E juste à 0,1 près.

## 2. Risques et provision (35 min)

1. Dans le tableau « Risques », écrivez 3 risques du cas au moins. Pour chacun, donnez la probabilité et l'impact (de 1 à 3), la criticité (probabilité × impact), une parade et un responsable.
2. Sur la ligne PROV, écrivez la provision : un tiers de la somme des (P − E) de toutes les tâches estimées, arrondi au jour le plus proche.

Indice : les remarques de l'équipe et les réponses du « dev » sont des risques.

Attendu : 3 risques au moins ; aucune tâche gonflée.

## 3. Affectations (30 min)

1. Prédisez : une personne passe de 100 % à 50 % sur une tâche. La durée double, reste la même ou baisse de moitié ?
2. Dans planning.gan, donnez à chaque tâche sa personne et sa part du temps (onglet Ressources, colonne « Unité »).
3. Calculez la durée de chaque tâche : durée = E ÷ affectation, en jours ouvrés.
4. Ajoutez la tâche « PROV Provision » dans le lot Mise en service.

Indice : 3 jours-personne à 60 % = 5 jours.

Attendu : une personne et sa part du temps sur chaque tâche.

## Pour finir

- Vérifiez : total des E entre 42 et 46 jours-personne.
- Complétez TP3/rendu.md et planning.gan, puis faites un commit « TP3 ».
- Fini en avance ? Les bonus sont dans bonus.md.
