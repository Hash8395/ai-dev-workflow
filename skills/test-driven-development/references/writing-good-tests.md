# Écrire de bons tests

## Nommer

Le nom du test décrit le comportement, pas la fonction.

- Bien : `refuse un montant négatif`
- Mal : `test_calculate_total_2`

## Structure

Un test suit trois temps lisibles : préparation, action, vérification. Si la préparation dépasse dix lignes, extrais une fabrique de données.

## Assertions

- Une assertion principale par test. Plusieurs vérifications d'un même comportement sont acceptable.
- Vérifie la valeur attendue, pas seulement que « ça ne plante pas ».
- Les messages d'échec doivent permettre de comprendre sans relire le code.

## Indépendance

- Un test ne dépend ni de l'ordre d'exécution, ni d'un état partagé.
- Chaque test prépare ce dont il a besoin.
- Pas de réseau, pas d'horloge réelle, pas de base de données partagée sans isolation.

## Ce qu'il ne faut pas tester

- Les détails d'implémentation (nom de fonction interne, ordre d'appels sans sens métier).
- Les bibliothèques tierces.
- Le framework lui-même.

## Cas limites utiles

- Vide, zéro, un, plusieurs.
- Valeur limite haute et basse.
- Entrée invalide, type inattendu, valeur absente.
- Échec d'une dépendance externe, si le code le gère.

## Anti-patrons

| Anti-patron | Pourquoi c'est un problème |
| --- | --- |
| Test qui passe toujours | Aucune valeur de preuve |
| Test qui teste le mock | Ne vérifie pas le vrai comportement |
| Test géant | Un échec ne dit pas quoi est cassé |
| Sommeil arbitraire | Lent et instable |
| Test commenté | Dette silencieuse : supprime-le ou répare-le |
