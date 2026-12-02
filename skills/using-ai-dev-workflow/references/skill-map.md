# Carte des skills

Référence rapide : quelle situation déclenche quel skill, et à quel niveau de workflow.

| Situation | Skill | Niveau | Sortie attendue |
| --- | --- | --- | --- |
| Dépôt vierge, `PROJECT.md` absent | `project-init` | 3 | `PROJECT.md`, `AGENTS.md` complété, structure proposée |
| Première session après init | `using-ai-dev-workflow` | — | contexte lu, tâche annoncée |
| Besoin flou, plusieurs approches possibles | `brainstorming` | 2-3 | design court validé dans `PROJECT.md` ou `docs/` |
| Comportement à formaliser avant de planifier | `writing-specs` | 2-3 | `docs/spec.md` avec `RF`, `AC` vérifiables |
| Spec validée, travail non trivial | `writing-plans` | 2-3 | `docs/plan.md` avec tâches référencées aux `AC` |
| Plan prêt à exécuter | `executing-plans` | 2-3 | tâches cochées, plan à jour |
| Comportement testable à écrire ou modifier | `test-driven-development` | 2-3 | test rouge, puis vert |
| Échec, résultat inattendu, régression | `systematic-debugging` | 1-3 | cause racine identifiée et corrigée |
| Avant de déclarer terminé | `verification-before-completion` | 1-3 | rapport de preuve |
| Dépendance, entrée externe, exposition, secrets | `security-baseline` | 1-3 | risques identifiés, garde-fous appliqués |

## Enchaînements typiques

**Nouvelle fonctionnalité**

```text
brainstorming → writing-specs → writing-plans → executing-plans
                                             → test-driven-development (pendant)
                                             → verification-before-completion (à la fin)
```

**Bug**

```text
systematic-debugging → test-driven-development (test de non-régression)
                     → verification-before-completion
```

**Nouveau projet**

```text
project-init → brainstorming (si le brief est incomplet)
             → writing-specs → writing-plans → executing-plans
```

## Ce que cette carte n'est pas

Ce n'est pas une obligation de tout charger. Un niveau 1 peut se contenter de `security-baseline` et `verification-before-completion`. La carte sert à choisir, pas à empiler.
