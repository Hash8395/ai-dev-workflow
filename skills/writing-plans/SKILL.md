---
name: Writing Plans
description: À charger quand un besoin validé demande plusieurs étapes. Produit un plan de tâches courtes avec vérification.
---

# Écrire un plan

Un plan sert à une chose : permettre d'exécuter sans réfléchir à la structure en cours de route.

Un bon plan est fait de tâches qu'on peut vérifier une par une. Pas d'étapes vagues du type « implémenter le backend ».

## Quand planifier

- **Niveau 1** : pas de plan. Le changement est compris, on le fait.
- **Niveau 2** : spec courte puis plan court, dans `docs/plan.md`, 3 à 8 tâches.
- **Niveau 3** : spec validée puis plan complet, avec design associé et validation avant exécution.

Si tu hésites entre deux niveaux, choisis le plus léger et dis-le.

## Format d'une tâche

Chaque tâche contient :

1. **Un identifiant** : `T1`, `T2`, etc.
2. **Un objectif** en une phrase, à l'infinitif.
3. **Les critères couverts** : `Couvre : AC-1, AC-3` (voir la spec).
4. **Les fichiers** exacts à créer ou modifier.
5. **Les interfaces** : ce que la tâche consomme et produit, avec la signature exacte.
6. **L'action** concrète, pas une intention.
7. **La vérification** : commande, test ou observation qui prouve que la tâche est faite.
8. **Les dépendances** éventuelles (`après T2`).

Le plan commence par une section `## Contraintes globales` : versions minimales, conventions de nommage, plateformes. Ces contraintes s'appliquent à toutes les tâches et évitent de les redécouvrir à chaque étape.

Une tâche doit tenir entre 2 et 15 minutes. Plus longue, découpe-la. Plus courte, regroupe-la.

## Ordre

1. Les fondations d'abord : structure, configuration minimale, test de fumée.
2. Ensuite le comportement, idéalement en test d'abord (voir `test-driven-development`).
3. L'intégration et les cas limites.
4. La vérification finale (voir `verification-before-completion`).

Chaque tâche doit laisser le projet dans un état qui fonctionne ou qui échoue de façon connue. Pas de demi-état silencieux.

## Écrire le fichier

Utilise `references/plan.template.md`. Le plan vit dans `docs/plan.md` et reste à jour pendant l'exécution : une tâche faite est cochée, une tâche abandonnée est expliquée.

## Ce que le plan n'est pas

- Une reformulation du design.
- Une liste de fichiers à créer sans vérification.
- Un document de 40 tâches pour un changement de 30 lignes.
- Un engagement immuable : si la réalité contredit le plan, on met le plan à jour et on explique.

## Avant d'exécuter

Fais valider le plan si le travail est structurant. Pour un niveau 2, un accord rapide suffit. Ensuite, charge `executing-plans`.
