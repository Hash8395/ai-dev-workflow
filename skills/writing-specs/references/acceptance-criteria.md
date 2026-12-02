# Écrire des critères d'acceptation

Un critère d'acceptation est une phrase qu'on peut vérifier sans interpréter. S'il faut discuter pour savoir s'il est rempli, il est mal écrit.

## Forme

**Étant donné** [un contexte], **quand** [une action], **alors** [un résultat observable].

Exemples :

- Étant donné une chaîne vide, quand j'appelle `slugify`, alors je reçois une chaîne vide.
- Étant donné un montant négatif, quand je valide le formulaire, alors un message d'erreur s'affiche et rien n'est enregistré.
- Étant donné un fichier de 2 Go, quand je lance l'analyse, alors la mémoire reste sous 200 Mo.

Une checklist convient aussi :

- [ ] Un fichier sans droit de lecture produit une erreur explicite, pas un plantage.

## Règles

1. **Un comportement par critère.** Deux « et » cachent souvent deux critères.
2. **Observable de l'extérieur.** Le résultat se voit dans une sortie, un fichier, une réponse, un état. Pas « la fonction interne est appelée ».
3. **Sans choix d'implémentation.** « Utilise Redis » est du design, pas un critère.
4. **Testable.** Si aucun test ne peut l'exprimer, décris l'observation manuelle.
5. **Cas limites inclus.** Vide, zéro, un, plusieurs, entrée invalide, échec d'une dépendance.
6. **Pas de critère creux.** « Le code est propre » n'est pas vérifiable.

## Couverture

- Chaque `RF` a au moins un `AC`.
- Chaque `AC` a au moins une tâche dans le plan.
- Chaque `AC` a une vérification dans `verification-before-completion`.

Un `AC` sans test ni observation est une intention déguisée.

## Nombre

Pour un niveau 2 : 3 à 8 critères suffisent. Au-delà, le travail mérite d'être découpé ou la spec est trop large.

## Anti-patrons

| Anti-patron | Problème |
| --- | --- |
| « Ça marche correctement » | Rien à vérifier |
| « L'utilisateur est satisfait » | Non observable |
| « Optimisé » | Sans seuil mesurable |
| « Gère les erreurs » | Lesquelles, avec quel comportement ? |
| Critère qui décrit le code | Ce n'est pas un comportement |
