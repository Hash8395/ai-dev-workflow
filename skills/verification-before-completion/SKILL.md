---
name: Verification Before Completion
description: À charger avant d'annoncer qu'un travail est terminé. Exige une preuve exécutée pour chaque affirmation.
---

# Vérifier avant de conclure

Le travail n'est pas terminé quand le code est écrit. Il est terminé quand tu peux le prouver.

## Règle

Chaque affirmation doit avoir une preuve :

| Affirmation | Preuve |
| --- | --- |
| « La fonctionnalité marche » | commande ou test exécuté, avec le résultat |
| « Les tests passent » | sortie de la suite, pas une supposition |
| « Il n'y a pas de régression » | tests existants exécutés |
| « C'est sécurisé » | points de contrôle vérifiés, risques restants listés |
| « C'est documenté » | fichier mis à jour, pas un TODO |

Si tu ne peux pas prouver, ne l'affirme pas. Dis : « non vérifié, voici pourquoi ».

## Checklist

### 1. Exigences

- [ ] Chaque point demandé est couvert, ou explicitement reporté.
- [ ] Si une spec existe : chaque `AC` est vérifié, ou son absence est justifiée.
- [ ] Le comportement correspond à ce qui a été validé, pas à ce que tu as supposé.

### 2. Exécution

- [ ] Tests unitaires exécutés, résultat connu.
- [ ] Tests d'intégration ou de fumée exécutés si le projet en a.
- [ ] Lint, formatage ou typage exécutés si le projet en a.
- [ ] Build ou démarrage réussi, si applicable.

### 3. Vérification manuelle

- [ ] Le parcours principal a été observé, pas seulement déduit.
- [ ] Un cas d'erreur au moins a été essayé.
- [ ] Si l'interface est visuelle et sans test automatisé : décris ce que tu as vérifié.

### 4. Sécurité rapide

- [ ] Aucun secret ajouté.
- [ ] Entrées nouvelles validées.
- [ ] Dépendances nouvelles justifiées et vérifiées.
- [ ] Erreurs et logs ne divulguent rien de sensible.
- [ ] Pour un changement à risque : charge `security-baseline`.

### 5. Documentation et état

- [ ] `docs/plan.md` à jour.
- [ ] Décisions structurantes enregistrées dans `PROJECT.md`.
- [ ] Aucun fichier temporaire, commentaire mort ou code de debug laissé.

## Rapport final

Format court, dans la réponse :

```text
Fait :
- [changement 1]
- [changement 2]

Vérifié :
- `commande` → [résultat]
- [observation manuelle]

Non vérifié / risques :
- [ce qui reste incertain]

Reste à faire :
- [si applicable]
```

## Erreurs fréquentes

- « Les tests devraient passer » : lance-les.
- « C'est un petit changement, pas besoin de tester » : les petits changements cassent aussi.
- « Ça marchait tout à l'heure » : vérifie l'état actuel.
- Cocher une case parce que le code a l'air correct : une case cochée est une preuve, pas une opinion.
