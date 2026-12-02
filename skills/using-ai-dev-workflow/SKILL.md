---
name: Using AI Dev Workflow
description: À charger au début d'une session ou pour choisir le bon skill. Contient le routage et le rituel de session.
---

# Utiliser AI Dev Workflow

Ce skill est le point d'entrée. Il ne remplace pas les autres skills : il indique lequel charger.

## La règle

Avant toute action non triviale — coder, modifier, explorer, poser une question de conception — vérifie si un skill s'applique.

Si un skill s'applique, charge-le et applique-le. Annonce « J'utilise X pour Y » en une ligne.

Une tâche triviale reste triviale : corriger une faute dans un README ne demande pas de plan. Mais dès qu'il y a un choix, un comportement nouveau ou un risque, un skill existe probablement pour ça.

**Priorité :** les skills de process passent avant les skills d'implémentation. D'abord comprendre et planifier, ensuite construire.

## Rituel de début de session

1. Lire `PROJECT.md`. S'il n'existe pas, charger `project-init`.
2. Lire `docs/plan.md` s'il existe.
3. Vérifier `git status` et les fichiers concernés.
4. Annoncer : tâche comprise, niveau de workflow, fichiers à toucher.

Ne jamais coder avant cette annonce.

## Rituel de fin de tâche

1. Charger `verification-before-completion`.
2. Rapporter : fichiers touchés, commandes et tests exécutés avec leur résultat, risques restants.
3. Mettre à jour `docs/plan.md` si un plan existe.
4. Enregistrer dans `PROJECT.md` toute décision qui survivra à la session.

## Table de routage

| Situation | Skill à charger |
| --- | --- |
| Dépôt vierge, première session | `project-init` |
| Nouvelle fonctionnalité, comportement à définir | `brainstorming` puis `writing-specs` |
| Comportement validé, à formaliser | `writing-specs` puis `writing-plans` |
| Plan existant à exécuter | `executing-plans` |
| Écriture de code avec comportement testable | `test-driven-development` |
| Bug, résultat inattendu, régression | `systematic-debugging` |
| Avant de dire « c'est fini » | `verification-before-completion` |
| Nouvelle dépendance, entrée externe, exposition réseau | `security-baseline` |

## Signaux d'alerte

Ces pensées signifient qu'il faut s'arrêter et vérifier le routage :

| Pensée | Réalité |
| --- | --- |
| « C'est juste une petite question » | Une question de conception est une tâche. Vérifie le routage. |
| « Je regarde le code d'abord » | Le skill dit comment regarder. |
| « Ce skill est excessif ici » | Si un skill existe pour ce cas, applique-le ou justifie l'écart. |
| « Je connais déjà ce skill » | Les skills évoluent. Relis la version courante. |
| « Je le fais d'abord, je vérifie après » | La vérification fait partie du travail, pas de l'après. |

## Économie de contexte

Garde le contexte utile : lectures ciblées, sorties bornées, reprise depuis `docs/plan.md`. Détail et pièges : `references/context-economy.md`.

## Precedence

Les instructions de l'utilisateur priment sur les skills, qui priment sur le comportement par défaut. Si l'utilisateur demande explicitement d'ignorer une étape, fais-le et dis ce qui n'a pas été fait.
