# Décisions de conception

Ce document explique **pourquoi** le template est ainsi. Il sert à éviter de re-débattre les mêmes choix et à comprendre ce qu'on peut changer sans casser la cohérence.

## 1. Template universel, pas une collection de starters

Un seul dépôt, utilisé pour créer de nouveaux projets. L'agent adapte la structure au projet réel pendant `project-init`.

Conséquence : aucun `src/`, aucune stack, aucun framework dans le template. Un starter par langage serait plus rapide au départ et plus coûteux à maintenir, puis finirait par diverger.

## 2. Workflow adaptatif

Trois niveaux (retouche, fonctionnalité, structurant). La méthode suit la taille et le risque.

Conséquence : `AGENTS.md` demande d'annoncer le niveau, mais n'impose jamais un plan pour une virgule. Une règle unique et lourde serait ignorée ; une règle proportionnée est suivie.

## 3. Sécurité systématique

La sécurité est présente dans toutes les tâches, avec une profondeur proportionnée.

Conséquence : `security-baseline` est un skill à part entière, pas une annexe. Il ne dit jamais « c'est sécurisé », il dit ce qui a été vérifié.

## 4. Simplicité

- Un agent principal. Pas de sous-agents obligatoires, pas de worktrees.
- Skills chargées à la demande.
- KISS et YAGNI : pas d'abstraction sans besoin démontré.
- Une seule source de vérité par information.

Conséquence : les skills de Superpowers qui reposent sur la parallélisation (`dispatching-parallel-agents`, `subagent-driven-development`, `using-git-worktrees`) ne sont pas repris.

## 5. Écosystème What Did My AI Build?!

Deux dépôts indépendants. What Did My AI Build?! est un skill compagnon, jamais une dépendance. Aucun code ni règle du skill n'est dupliqué ici.

## 6. Documentation adaptative

`PROJECT.md` porte le contexte durable. `docs/plan.md` porte l'état courant. Le reste est créé quand une décision réelle le justifie.

Conséquence : pas d'arborescence documentaire complète par défaut. Un document vide est une dette déguisée.

## Inspiration : ce qui est repris de Superpowers

[Superpowers](https://github.com/obra/superpowers) est un framework de skills pour agents de codage. La structure s'en inspire directement.

**Repris :**

- Un dossier autonome par skill sous `skills/`, avec `SKILL.md` et ses fichiers de support.
- Un skill bootstrap (`using-ai-dev-workflow`) qui route vers le bon skill avant d'agir.
- La priorité du process sur l'implémentation : clarifier, planifier, exécuter, vérifier.
- Des `description` écrites comme des déclencheurs de situation.
- La règle « preuve avant conclusion » (`verification-before-completion`).
- Le cycle rouge-vert-refactor et le débogage par cause racine.

**Écarté :**

- Les manifests multi-harnais, hooks, scripts d'installation, tests d'infrastructure et télémétrie : ce n'est pas un plugin distribué, c'est un template de projet.
- Les sous-agents, worktrees et workflows parallèles : contraires à la décision de simplicité.
- Le ton impératif extrême du bootstrap de Superpowers : le cadre doit rester lisible et proportionné.
- Le `AGENTS.md` de Superpowers est un guide de contribution à son propre dépôt. Ici, `AGENTS.md` est destiné aux agents des projets dérivés ; les règles de contribution vivent dans `CONTRIBUTING.md`.

## Non-objectifs

- Un score de qualité ou de maîtrise.
- Une interface graphique.
- Un système multi-agents.
- Une compatibilité multi-outils complète dès la V1 (OpenCode d'abord, avec un format portable).
- Une documentation exhaustive générée automatiquement.

## Points ouverts

- Expérience exacte du premier lancement : ce skill la définit, elle reste à éprouver sur de vrais projets.
- Profils spécialisés : aujourd'hui de simples indices dans `project-init`, pas des templates.
- Compatibilité Claude Code / Cursor : le layout `skills/` la rend possible, elle n'est pas encore testée.
- Publication : nom du dépôt et licence à confirmer avant publication.
