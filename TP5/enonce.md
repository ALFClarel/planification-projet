# TP5, partie 1 — Réseau et chemin critique
J3 matin, 120 min

Thomas veut savoir quelles tâches ne doivent surtout pas glisser.

Ouvrez TP5/donnees.md.

Votre planning.gan est en retard ou cassé ? Remplacez-le par TP5/depart.gan, le corrigé du TP précédent.

## 1. Les liens (25 min)

1. Dans planning.gan, créez tous les liens décrits par les phrases de TP5/donnees.md, avec leurs décalages.
2. Pour régler un lien, ouvrez les propriétés de la tâche qui suit, onglet Prédécesseurs : « Relation » donne le type du lien, « Retard » le décalage.

Indice : « Commence quand … est fini » = fin → début ; « 2 jours après » = décalage de 2.

Attendu : tous les liens de chaque phrase.

## 2. Le calcul à la main (65 min)

1. Remplissez le tableau « Calcul », une ligne par tâche et par jalon.
2. Au plus tôt, du début vers la fin : fin = début + durée.
3. Au plus tard, de la fin vers le début : début = fin − durée.
4. Marge = début au plus tard − début au plus tôt.

Indice : avec plusieurs tâches avant, prenez la plus tardive des fins. Avec plusieurs tâches après, prenez le plus petit des débuts au plus tard.

Attendu : la plus grande fin au plus tôt = la durée du projet.

## 3. Le chemin critique (15 min)

1. Prédisez : d'après votre calcul à la main, quelles tâches sont critiques ?
2. Listez dans l'ordre les tâches à marge nulle : elles forment le chemin critique.
3. Donnez la durée du projet en jours ouvrés.

Indice : vérifiez avec « Afficher le chemin critique » dans GanttProject.

Attendu : une durée qui tient avant la mise en service imposée.

## Pour finir

- Relecture croisée (5 min) : comparez la durée du projet et le chemin critique avec votre binôme.
- Complétez TP5/rendu.md et planning.gan, puis faites un commit « TP5 partie 1 ».
- Fini en avance ? Les bonus sont dans bonus.md.

# TP5, partie 2 — Surcharge et baseline
J3 après-midi, 120 min

Certains jours, un développeur a deux tâches en même temps : il ne pourra pas tout faire. La date de mise en service ne change pas.

Ouvrez le dossier TP5-partie2 seulement après le débrief de la partie 1 : il en contient le corrigé. Ouvrez alors TP5-partie2/donnees-2.md.

Votre planning.gan est en retard ou cassé ? Remplacez-le par TP5-partie2/depart.gan, le corrigé de la partie 1.

## 1. La surcharge (70 min)

1. Prédisez : pour supprimer la surcharge, faut-il reculer la fin du projet ?
2. Dans le Diagramme des Ressources, trouvez qui dépasse 100 %, et quand.
3. Décalez une tâche non critique, sans dépasser sa marge. Prenez le plus petit décalage qui supprime la surcharge (champ « Retard » du lien qui la précède).
4. Dans rendu.md, notez la tâche décalée, le nombre de jours et la date de fin du projet.

Indice : les marges sont dans donnees-2.md. Si la marge est trop petite, la fin du projet recule.

Attendu : plus aucune barre au-dessus de 100 %.

## 2. La baseline (50 min)

1. Prédisez : après le nouvel état de référence, la date de fin change-t-elle ?
2. Après le décalage, enregistrez un état de référence : « Etats de référence du projet… », puis « Nouvel état de référence ».

Indice : c'est la photo du planning validé : on y comparera le réel au TP7.

Attendu : la même date de fin qu'avant le décalage.

## Pour finir

- Vérifiez : date de fin inchangée après le décalage.
- Complétez TP5/rendu.md et planning.gan, puis faites un commit « TP5 partie 2 ».
- Fini en avance ? Les bonus sont dans bonus.md.
