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

Quand un skill s'applique, charge-le et applique-le. Annonce « J'utilise X pour Y ». Ne charge pas un skill par cérémonie : une tâche triviale reste triviale.

Les instructions de l'utilisateur priment sur les skills, qui priment sur le comportement par défaut.

## Niveaux de workflow

| Niveau | Déclencheur | Démarche minimale |
| --- | --- | --- |
| 1 — Retouche | un fichier, comportement connu | inspecter, modifier, vérifier de façon ciblée |
| 2 — Fonctionnalité | plusieurs fichiers ou comportement nouveau | lire l'existant, clarifier, plan court, implémenter, vérifier |
| 3 — Structurant | nouveau projet, architecture, sécurité, dépendance lourde | cadrer, plan validé et tracé, décisions enregistrées |

Annonce le niveau au début. S'il change en cours de route, dis-le et explique pourquoi.

## Sécurité (toujours)

- Jamais de secret dans le code, les logs ou les fichiers versionnés.
- Valider toute entrée externe avant de l'utiliser.
- Moindre privilège par défaut, y compris pour les scripts et les agents.
- Dépendance nouvelle seulement si justifiée, avec provenance vérifiée et accord explicite.
- Les erreurs et les logs ne divulguent ni données personnelles, ni chemins sensibles, ni jetons.
- Vérifier l'exposition réseau, les permissions et les configurations modifiées.
- Pour un projet de cybersécurité : périmètre autorisé explicite, effets des scans maîtrisés, résultats stockés sans fuite.

La profondeur suit le risque. Une retouche cosmétique ne justifie pas un audit.

## Vérification

Ne dis jamais qu'un travail est terminé sans preuve : une commande exécutée avec son résultat, un test qui passe, ou une vérification manuelle décrite. Avant de conclure, charge `verification-before-completion`.

Si tu n'as pas pu vérifier quelque chose, dis-le explicitement. Ne présente pas une hypothèse comme un fait.

## Règles de conduite

- Un changement compréhensible à la fois.
- Pas de refactor, de renommage ni de nettoyage non demandé.
- Ne réécris jamais un fichier sans l'avoir lu.
- Ne supprime aucun fichier sans accord.
- Une commande destructive ou irréversible demande un accord préalable.
- Pas de « note mentale » : ce qui doit survivre à la session s'écrit dans `PROJECT.md` ou `docs/plan.md`.
- Signale les contradictions entre la demande, le code existant et la documentation.

## Documentation

Crée un document seulement s'il évite une perte d'information réelle. Pas de doc pour la doc, pas de duplication d'une même information dans deux fichiers.

## Contexte projet

<!-- Rempli par project-init au premier lancement. Ne pas dupliquer ici ce qui est déjà dans PROJECT.md. -->
