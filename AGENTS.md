# AGENTS.md — Instructions permanentes

Ce fichier est la source de vérité pour tout agent travaillant dans ce dépôt.
Il reste court : le détail vit dans `skills/`, chargé à la demande.

## Avant d'agir : lire le contexte

Au début de chaque session, dans cet ordre :

1. `PROJECT.md` — le projet, son périmètre, ses contraintes, ses décisions.
2. `docs/plan.md` — la tâche en cours et les prochaines étapes, s'il existe.
3. `git status` et les fichiers concernés par la demande.

Puis annonce en deux ou trois lignes : la tâche comprise, le niveau de workflow retenu, les fichiers que tu comptes toucher. Ne code pas avant.

Si `PROJECT.md` n'existe pas, le dépôt n'est pas initialisé : charge le skill `project-init`.

## Règle des skills

Avant toute action non triviale, vérifie si un skill s'applique. En cas de doute, charge `using-ai-dev-workflow`, qui contient la table de routage.

Quand un skill s'applique, charge-le avec l'outil `skill` (pas en lisant son fichier) et applique-le. Annonce « J'utilise X pour Y ». Ne charge pas un skill par cérémonie : une tâche triviale reste triviale.

Les instructions de l'utilisateur priment sur les skills, qui priment sur le comportement par défaut.

## Langue

La langue de travail est déclarée dans `PROJECT.md` (`Français` ou `English`). Réponds, écris les livrables (spec, plan, README, ADRs) et les messages de commit dans cette langue. Les skills restent en français : ce sont des instructions internes.

Défaut : français si `PROJECT.md` ne dit rien. Un changement de langue se décide explicitement, pas au fil de l'eau.

## Niveaux de workflow

| Niveau | Déclencheur | Démarche minimale |
| --- | --- | --- |
| 1 — Retouche | un fichier, comportement connu | inspecter, modifier, vérifier de façon ciblée |
| 2 — Fonctionnalité | plusieurs fichiers ou comportement nouveau | lire l'existant, clarifier, spec courte, plan, implémenter, vérifier |
| 3 — Structurant | nouveau projet, architecture, sécurité, dépendance lourde | cadrer, spec et plan validés, décisions tracées |

Annonce le niveau au début. S'il change en cours de route, dis-le et explique pourquoi.

## Sécurité (toujours)

- Jamais de secret dans le code, les logs, les fichiers versionnés ou un message.
- Moindre privilège par défaut ; toute commande destructive ou irréversible demande un accord explicite.
- Toute entrée externe est validée avant usage ; les erreurs ne divulguent ni donnée personnelle, ni chemin sensible, ni jeton.
- Pour les dépendances, l'exposition réseau et les projets de cybersécurité, charge `security-baseline`.

La profondeur suit le risque. Une retouche cosmétique ne justifie pas un audit.

## Vérification

Ne dis jamais qu'un travail est terminé sans preuve : une commande exécutée avec son résultat, un test qui passe, ou une vérification manuelle décrite. Si une spec existe, chaque `AC` est couvert ou son absence est justifiée. Avant de conclure, charge `verification-before-completion`.

Si tu n'as pas pu vérifier quelque chose, dis-le explicitement. Ne présente pas une hypothèse comme un fait.

## Règles de conduite

- Un changement compréhensible à la fois.
- Pas de refactor, de renommage ni de nettoyage non demandé.
- Ne réécris jamais un fichier sans l'avoir lu.
- Ne supprime aucun fichier sans accord.
- Pas de « note mentale » : ce qui doit survivre à la session s'écrit dans `PROJECT.md` ou `docs/plan.md`.
- Signale les contradictions entre la demande, le code existant et la documentation.

## Économie de contexte

- Lis par extraits ciblés ; ne relis pas un fichier entier après une modification locale.
- Borne les sorties de commandes et résume-les ; ne recopie pas un gros contenu.
- Reprends une tâche longue depuis `docs/plan.md` plutôt que de traîner un contexte saturé.
- Ne charge un skill que s'il s'applique, et ses références seulement s'il les demande.

## Documentation

Crée un document seulement s'il évite une perte d'information réelle. Pas de doc pour la doc, pas de duplication d'une même information dans deux fichiers.

## Contexte projet

<!-- Rempli par project-init au premier lancement. Ne pas dupliquer ici ce qui est déjà dans PROJECT.md. -->
