---
name: Executing Plans
description: À charger quand un plan validé doit être exécuté. Avance tâche par tâche dans la session courante, sans sous-agents ni worktree.
---

# Exécuter un plan

Tu exécutes `docs/plan.md` dans la session courante, avec un seul agent. Pas de sous-agents, pas de worktree, pas de branches parallèles.

## Boucle

Pour chaque tâche, dans l'ordre :

1. **Relis la tâche** et les fichiers qu'elle mentionne. Ne travaille pas de mémoire.
2. **Annonce** ce que tu vas faire en une ligne.
3. **Exécute** l'action.
4. **Vérifie** avec la commande ou l'observation prévue par la tâche.
5. **Mets à jour** `docs/plan.md` : statut, journal si écart.
6. **Passe à la suivante.**

Une tâche n'est cochée que si sa vérification a été exécutée et a réussi.

## Si une tâche échoue

- Ne force pas. Diagnostique avec `systematic-debugging`.
- Si l'écart est mineur et sans impact sur le plan, corrige et note-le dans le journal.
- Si l'écart change le plan, arrête-toi, explique, propose une mise à jour du plan et attends l'accord.
- Trois tentatives infructueuses sur le même point : arrête, change d'approche, ou demande.

## Périmètre

- Ne fais que ce que la tâche demande.
- Pas de refactor opportuniste, pas de renommage, pas de « pendant que j'y suis ».
- Si tu repères un problème hors périmètre, note-le dans le journal du plan. Ne le corrige pas sans accord.

## Rythme de commit

Si le dépôt est sous Git :

- Un commit par tâche cohérente, ou par groupe de tâches liées.
- Message qui dit le quoi, pas le comment.
- Ne commite jamais de secrets, de fichiers temporaires ou de code commenté mort.

Si l'utilisateur ne veut pas de commits intermédiaires, respecte-le et dis-le dans le rapport final.

## Fin d'exécution

Quand toutes les tâches sont faites :

1. Charge `verification-before-completion`.
2. Produis le rapport de preuve.
3. Mets `docs/plan.md` à jour : statut terminé, reste-à-faire éventuel.
4. Signale ce qui n'a pas été vérifié.

Ne déclare pas le plan terminé s'il reste une tâche non cochée. Dis explicitement ce qui reste.
