---
name: Writing Specs
description: À charger avant de concevoir une fonctionnalité non triviale. Produit une spec courte avec des critères d'acceptation vérifiables.
---

# Écrire une spec

Une spec est le contrat du **quoi**. Elle dit ce qui doit être vrai quand le travail sera terminé, sans dire comment y arriver.

Elle se place avant le design (le comment) et avant le plan (l'ordre). C'est le principe du Spec-Driven Development : la spec est la source de vérité, le plan s'y réfère, la vérification la contrôle.

## Quand écrire une spec

- **Niveau 1** : pas de spec. Le comportement est évident.
- **Niveau 2** : une spec courte dans `docs/spec.md`, avec une section `## Design` si le comment mérite deux lignes.
- **Niveau 3** : une spec par fonctionnalité dans `docs/specs/`, design séparé.

Si le besoin est clair et tient en une phrase testable, la spec peut tenir en quelques lignes. Elle ne doit pas devenir un rituel.

## Contenu

Utilise `references/spec.template.md`.

- **Problème** : ce qui ne va pas aujourd'hui, en termes d'utilisateur.
- **Scénarios** : les parcours réels, pas les fonctionnalités abstraites.
- **Exigences fonctionnelles** : numérotées `RF-1`, `RF-2`.
- **Exigences non fonctionnelles** : `RNF-1` (performance, sécurité, compatibilité, accessibilité).
- **Critères d'acceptation** : numérotés `AC-1`, chacun vérifiable.
- **Hors périmètre** : ce que la spec ne couvre pas.
- **Questions ouvertes** : ce qui reste à trancher, avec qui.

## La règle des critères d'acceptation

Chaque `AC` doit pouvoir être vérifié par une observation ou un test. Voir `references/acceptance-criteria.md`.

- Un critère = un comportement observable.
- Pas de détail d'implémentation (« utilise un cache ») : c'est du design.
- Pas de critère invérifiable (« l'interface est agréable ») sans définition concrète.
- Les cas limites qui comptent font partie des critères.

## Traçabilité

- Chaque tâche du plan indique les `AC` qu'elle couvre (`Couvre : AC-1, AC-3`).
- Un `AC` sans tâche est une exigence orpheline : soit il manque une tâche, soit il sort du périmètre.
- `verification-before-completion` vérifie la couverture finale.

## Ce que la spec n'est pas

- Un document de design : les choix techniques vont dans le design.
- Un plan : l'ordre des tâches va dans `docs/plan.md`.
- Une reformulation du brief : elle tranche ce que le brief laisse ouvert.
- Un document long : si elle dépasse une page pour un niveau 2, découpe le travail.

## Enchaînement

Spec validée par l'utilisateur → `writing-plans` si le travail demande plusieurs tâches → `executing-plans`.

Une spec non validée ne se planifie pas. Si l'utilisateur conteste un `AC`, corrige la spec avant d'aller plus loin.
