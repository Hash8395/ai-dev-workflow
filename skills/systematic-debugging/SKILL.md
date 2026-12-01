---
name: Systematic Debugging
description: À charger dès qu'un comportement est inattendu : erreur, test qui échoue, régression, résultat incohérent. Remplace l'essai-erreur par une recherche de cause racine en quatre phases.
---

# Déboguer méthodiquement

Le débogage au hasard produit des correctifs qui cachent le problème. Ce skill remplace « je change ça et je regarde » par une démarche reproductible.

## Phase 1 — Reproduire

- Obtiens une reproduction fiable : commande, test, scénario.
- Note ce qui est attendu et ce qui se passe réellement.
- Réduis la reproduction au plus petit cas qui échoue encore.
- Si tu ne peux pas reproduire, dis-le : le problème n'est pas compris.

## Phase 2 — Localiser

- Lis le message d'erreur et la pile d'appels en entier. Ne devine pas.
- Identifie le dernier endroit où la donnée est correcte et le premier où elle ne l'est plus.
- Utilise les outils disponibles : logs, test ciblé, instrument minimum, `git bisect`.
- Formule une hypothèse vérifiable, pas une intuition.

## Phase 3 — Comprendre la cause racine

Pose la question « pourquoi » jusqu'à ce que la réponse ne soit plus « parce que c'est comme ça ».

- Le bug vient-il du code, d'une hypothèse fausse, d'une donnée, d'une dépendance ?
- Existe-t-il un autre endroit avec le même défaut ?
- La correction envisagée traite-t-elle la cause, ou seulement le symptôme ?

Si tu ne peux pas expliquer le bug en une phrase, tu ne l'as pas compris.

## Phase 4 — Corriger et prouver

1. Écris un test qui échoue à cause du bug (voir `test-driven-development`).
2. Corrige la cause.
3. Vérifie que le test passe et que les autres passent aussi.
4. Cherche les autres occurrences du même défaut.

## Règles

- Une hypothèse à la fois. Si elle est fausse, note pourquoi et passe à la suivante.
- Ne modifie pas plusieurs choses en même temps : tu ne saurais pas ce qui a corrigé.
- Ne désactive pas un test pour faire passer la suite.
- Ne masque pas une erreur avec un `try` ou un `catch` silencieux.
- Après trois tentatives infructueuses, arrête et change d'approche ou demande.

## Techniques

Voir `references/root-cause-tracing.md`.

## Avant de conclure

Charge `verification-before-completion`. Un bug corrigé sans preuve n'est pas corrigé.
