# Contribuer au template

Ce dépôt est un template de départ. Il doit rester petit, portable et prévisible. Une contribution est acceptée si elle rend le workflow plus clair ou plus fiable, pas s'il ajoute des capacités.

## Règles

- **Pas de dépendance** : aucun package, service ou binaire requis pour utiliser le template.
- **Pas de spécificité d'outil dans le corps des skills** : les skills parlent en actions (« lire un fichier », « lancer les tests »). Les détails propres à OpenCode restent dans `opencode.json` ou `.opencode/`.
- **Un skill = un dossier autonome** sous `skills/<id>/`, avec un `SKILL.md` et ses fichiers de support.
- **Le `description` déclenche** : il décrit la situation d'usage, pas le contenu du skill, et reste sous 20 mots (il est envoyé à chaque étape du modèle).
- **Langue** : les instructions et les skills (`AGENTS.md`, `CONTRIBUTING.md`, `skills/`, `.opencode/`) sont en français ; la documentation publique (`README.md`, `docs/`) est en anglais. Chaque projet dérivé choisit sa langue de travail à l'init (français ou anglais), stockée dans `PROJECT.md`. Voir la décision 8 dans `docs/design-decisions.md`. Le code et les identifiants restent en anglais.
- **`AGENTS.md` reste court.** Une règle qui prend plus de trois lignes va dans un skill.

## Ajouter ou modifier un skill

1. Créer `skills/<id>/SKILL.md` avec `name` et `description`.
2. Écrire le corps en instructions actionnables, sans remplissage.
3. Mettre les références, modèles et scripts dans le dossier du skill.
4. Mettre à jour `skills/using-ai-dev-workflow/references/skill-map.md`.
5. Tester sur un vrai mini-projet : le skill se déclenche-t-il au bon moment, et produit-il le résultat attendu ?
6. Si le changement modifie une décision de conception, mettre à jour `docs/design-decisions.md`.

## Tester une modification

Un skill n'est pas validé parce qu'il se lit bien. Il est validé s'il change le comportement d'un agent sur un cas réel.

Minimum : lancer le template sur un mini-projet, observer si les skills se déclenchent, et noter les écarts.

## Ce qui sera refusé

- Un skill qui duplique une règle déjà présente dans `AGENTS.md`.
- Une abstraction, un framework ou une couche de configuration sans besoin démontré.
- Une dépendance à un fournisseur, un modèle ou un service payant.
- De la documentation générée automatiquement sans valeur vérifiée.
