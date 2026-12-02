# AI Dev Workflow

> Un template de projet pour cadrer le développement assisté par IA — de l'idée à la vérification.

## Pourquoi

Une session de vibe coding part vite en vrille : l'agent code avant d'avoir compris, invente une structure, oublie de tester, puis annonce que « c'est fini » sans preuve. Ce template fournit un cadre léger : des instructions courtes, des skills chargées à la demande et un parcours d'initialisation explicite.

Le but n'est pas de brider l'agent. C'est de lui donner assez de contexte et de méthode pour qu'il travaille juste, sans transformer chaque tâche en cérémonie.

## Ce que le template fait

- Lit le contexte du projet au démarrage de session et annonce ce qu'il va faire.
- Pose les bonnes questions avant de construire, pas après.
- Planifie quand la complexité le justifie, et pas pour une virgule.
- Exige une preuve avant de déclarer un travail terminé.
- Applique un socle de sécurité proportionné au risque.
- Conserve les décisions et l'état du projet dans des fichiers versionnés.

## Ce qu'il ne fait pas

- Aucune stack imposée : pas de `src/` prérempli, pas de framework par défaut.
- Aucune dépendance, aucun plugin, aucun service externe.
- Pas de sous-agents ni de worktrees obligatoires.
- Pas de documentation générée par défaut.
- Pas de score, pas de tableau de bord, pas de télémétrie.

## Démarrage

1. Créer un dépôt depuis ce template (`Use this template`) ou le cloner.
2. Ouvrir le dépôt dans OpenCode.
3. Lancer `/init`, ou demander simplement « initialise ce projet ».
4. Répondre aux questions de découverte.
5. L'agent génère `PROJECT.md`, adapte `AGENTS.md` et propose une structure adaptée au projet.

L'initialisation ne code rien. Elle produit le contexte qui rend les sessions suivantes cadrées.

## Structure

```text
.
├── AGENTS.md                  # instructions permanentes des agents du projet
├── README.md                  # ce fichier
├── CONTRIBUTING.md            # règles pour faire évoluer le template
├── opencode.json              # découvre skills/
├── .opencode/
│   └── commands/
│       └── init.md            # commande /init
├── skills/                    # les skills, un dossier autonome par skill
│   ├── using-ai-dev-workflow/ # bootstrap : route vers le bon skill
│   ├── project-init/          # découverte et adaptation du projet
│   ├── brainstorming/         # clarifier le besoin avant de construire
│   ├── writing-specs/         # contrat du quoi et critères d'acceptation
│   ├── writing-plans/         # découper en tâches vérifiables
│   ├── executing-plans/       # exécuter le plan, sans sous-agents
│   ├── test-driven-development/
│   ├── systematic-debugging/
│   ├── verification-before-completion/
│   └── security-baseline/
└── docs/
    └── design-decisions.md    # pourquoi ces choix
```

Chaque skill est autonome : son `SKILL.md`, ses références et ses modèles vivent dans son dossier. Aucun fichier partagé à la racine des skills.

## Niveaux de workflow

Le niveau de méthode suit la taille et le risque de la tâche. Il est annoncé au début, pas deviné en cours de route.

| Niveau | Déclencheur | Démarche |
| --- | --- | --- |
| 1 — Retouche | un fichier, comportement connu | inspecter, modifier, vérifier de façon ciblée |
| 2 — Fonctionnalité | plusieurs fichiers ou comportement nouveau | lire l'existant, clarifier, spec courte, plan, implémenter, vérifier |
| 3 — Structurant | nouveau projet, architecture, sécurité, dépendance lourde | cadrer, spec et plan validés, décisions tracées |

## Modèle de session

**Démarrage** — l'agent lit `PROJECT.md` puis `docs/plan.md`, vérifie l'état Git, et annonce : la tâche comprise, le niveau de workflow, les fichiers qu'il compte toucher.

**Pendant** — un changement compréhensible à la fois. Pas de refactor non demandé.

**Fin** — un rapport court : fichiers touchés, commandes et tests exécutés avec leur résultat, risques restants, mise à jour de `docs/plan.md`.

## Spec-Driven Development

Pour toute fonctionnalité de niveau 2 ou 3, le « quoi » est formalisé avant le « comment » et l'ordre des tâches :

```text
brainstorming → writing-specs → writing-plans → executing-plans
```

La spec (`docs/spec.md`) contient des exigences numérotées et des critères d'acceptation vérifiables (`AC-1`, `AC-2`). Chaque tâche du plan indique les `AC` qu'elle couvre, et la vérification finale contrôle la couverture. Une exigence qui ne se retrouve ni dans le plan ni dans les tests est une spec morte.

Un petit changement ne demande pas de spec. Le seuil est explicite : niveau 2 minimum.

## Skills

| Skill | Rôle |
| --- | --- |
| `using-ai-dev-workflow` | savoir quel skill charger et quand |
| `project-init` | transformer un dépôt vierge en projet cadré |
| `brainstorming` | clarifier le besoin et le design |
| `writing-specs` | formaliser le quoi et les critères d'acceptation |
| `writing-plans` | produire un plan de tâches vérifiables |
| `executing-plans` | exécuter le plan dans la session courante |
| `test-driven-development` | écrire le test avant le code |
| `systematic-debugging` | chercher la cause racine, pas un symptôme |
| `verification-before-completion` | prouver que c'est fini |
| `security-baseline` | sécurité proportionnée au risque |

## Documentation

Un document n'est créé que s'il évite une perte d'information. Pas d'arborescence documentaire complète par défaut : elle se remplit à mesure que le projet en a besoin.

`PROJECT.md` porte le contexte durable. `docs/plan.md` porte l'état courant. Le reste (architecture, décisions, sécurité) apparaît quand une décision réelle le justifie.

## Inspiration

La structure s'inspire de [Superpowers](https://github.com/obra/superpowers) : skills autonomes, bootstrap de routage, priorité au process, preuve avant conclusion. Ce qui a été repris et ce qui a été écarté est documenté dans [`docs/design-decisions.md`](docs/design-decisions.md).

## Licence

MIT.
