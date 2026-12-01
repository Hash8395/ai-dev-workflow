---
name: Test Driven Development
description: À charger avant d'écrire ou de modifier du code dont le comportement peut être vérifié par un test. Impose le cycle rouge-vert-refactor.
---

# Développement guidé par les tests

Le test d'abord n'est pas une religion. C'est une manière de savoir ce que « fonctionne » veut dire avant d'écrire la fonction.

## Le cycle

1. **Rouge** : écris un test qui décrit le comportement attendu. Lance-le. Il doit échouer, pour la bonne raison.
2. **Vert** : écris le minimum de code pour le faire passer. Pas l'architecture complète, pas les cas futurs.
3. **Refactor** : améliore le code sans changer le comportement. Les tests restent verts.

Puis recommence pour le comportement suivant.

## Ce qui compte

- Un test qui n'a jamais échoué ne prouve rien. Vérifie le rouge.
- Un test qui teste l'implémentation plutôt que le comportement casse au moindre refactor.
- Un test lent, instable ou dépendant du réseau sera ignoré. Rends-le déterministe.
- Un seul comportement par test. Le nom du test dit le comportement.

## Quand ce n'est pas applicable

- Configuration pure, assets, documentation.
- Prototype jetable explicitement assumé comme tel.
- Interface visuelle sans framework de test : vérification manuelle décrite à la place.

Dans ces cas, dis-le et explique comment tu vérifies autrement. Ne saute pas les tests en silence.

## Ordre de travail

1. Comportement nominal.
2. Cas limites qui ont un sens métier.
3. Erreurs et entrées invalides.

Pas de test « pour la couverture ». Un test sans assertion utile est du bruit.

## Fichiers

Pose les tests là où le projet les attend déjà. S'il n'y a pas de convention, propose-la avant de créer une arborescence de tests.

Détails : `references/writing-good-tests.md`.
