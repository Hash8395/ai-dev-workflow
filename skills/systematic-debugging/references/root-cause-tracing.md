# Techniques de recherche de cause racine

## Bissection

- **Dans le temps** : `git bisect` entre le dernier commit qui marche et le premier qui casse. Réduit un historique de centaines de commits à une poignée de tests.
- **Dans le code** : coupe le traitement en deux, vérifie la donnée au milieu. Répète. Localise en `log n`.

## Observation

- Ajoute un log au plus près de la donnée suspecte, puis retire-le.
- Affiche la valeur réelle, pas seulement « on est passé ici ».
- Si un log n'apparaît pas, l'hypothèse de flux est fausse : c'est une information.

## Questionner les hypothèses

Liste ce que tu tiens pour vrai. Pour chaque point, demande « comment je le sais ? ». Un bug est souvent une hypothèse jamais vérifiée.

- La fonction reçoit-elle vraiment ces arguments ?
- Ce fichier est-il celui qui est chargé ?
- Cette configuration est-elle active dans cet environnement ?
- Cette dépendance est-elle la version attendue ?

## Réduire

- Remplace une entrée complexe par une entrée minimale qui reproduit encore.
- Supprime les couches une par une jusqu'à ce que le bug disparaisse.
- Si le bug disparaît en supprimant quelque chose, tu as trouvé une piste sérieuse.

## Différentiel

- Compare un cas qui marche et un cas qui échoue.
- La différence est la piste, pas la cause. Vérifie-la.
- Attention aux faux jumeaux : deux cas qui semblent identiques mais diffèrent par un état caché.

## Instrumentation ciblée

- Un test unitaire autour de la fonction suspecte vaut mieux que dix logs.
- Un test qui échoue donne une reproduction gratuite et permanente.
- Une fois le bug compris, garde ce test comme test de non-régression.

## Stop

Si tu tournes en rond :

- Relis le message d'erreur depuis le début.
- Vérifie que tu regardes le bon fichier, le bon environnement, la bonne version.
- Demande à l'utilisateur ce qui a changé récemment.
- Change de méthode : passe de l'observation à la bissection, ou l'inverse.
