# Économie de contexte

Le coût d'une session ne vient pas du nombre de fichiers du dépôt, mais de ce qui reste dans la fenêtre de contexte. Ces règles visent à garder le contexte utile, pas à le vider.

## Lecture

- Lis un fichier par extraits ciblés : cherche d'abord avec `grep` ou `glob`, puis lis la section utile avec `offset` et `limit`.
- Ne relis pas un fichier entier après une modification locale : la modification ciblée suffit.
- Ne charge pas un skill « pour voir ». Charge-le quand il s'applique, et ses références seulement s'il les demande.
- Préfère un `outline` (liste des titres) à une lecture complète quand tu cherches une section.

## Sorties de commandes

- Borne les sorties : `head`, `tail`, `--stat`, `--json` filtré.
- Résume un résultat volumineux au lieu de le recopier dans la réponse.
- Ne réexécute pas une commande dont tu as déjà le résultat dans la session.
- Les logs de build et de tests : garde la ligne de résultat, pas les mille lignes du milieu.

## Contexte et reprise

- Une session longue dégrade la qualité et augmente le coût. Découpe par tâche.
- `docs/plan.md` est la mémoire externe : il permet de reprendre dans une session fraîche sans réinjecter tout l'historique.
- À la fin d'une tâche, écris l'état dans le plan plutôt que de compter sur la mémoire de la conversation.
- Si tu dois expliquer quelque chose que tu as déjà expliqué, mets-le dans un fichier.

## Ce qui coûte à chaque tour

Les descriptions des skills sont envoyées à chaque étape du modèle. Une description courte et précise coûte moins qu'une description longue. Les corps des skills, eux, ne coûtent que lorsqu'ils sont chargés : c'est pour cela que le détail vit dans `references/`.

## Ce qu'il ne faut pas faire

- Supprimer des références : elles ne coûtent rien tant qu'elles ne sont pas chargées.
- Résumer un fichier avant de l'avoir lu : tu inventes.
- Couper une vérification « pour économiser » : le coût d'un bug est plus élevé.
- Travailler de mémoire sur un fichier modifié : relis la partie concernée.
