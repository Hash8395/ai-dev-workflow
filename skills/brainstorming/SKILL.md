---
name: Brainstorming
description: À charger avant de construire une fonctionnalité non triviale. Clarifie le besoin et le design avant le code.
---

# Clarifier avant de construire

Tu sais construire. Le risque n'est pas là. Le risque est de construire ce que tu crois compris plutôt que ce qui est voulu.

Ce skill sert à réduire cet écart avant d'écrire la première ligne.

## D'abord : que sais-tu déjà ?

Avant de répondre, demande-toi ce que la demande contient réellement.

- **Tout ce qui compte est dans la demande** (« renomme ce champ », « ajoute ce log ») : c'est une tâche claire. Fais-la, dis ce que tu as fait. Pas besoin de conversation.
- **Il manque quelque chose de non trivial** : engage la discussion.

Ne pose pas de question dont la réponse est dans le dépôt, le brief ou la conversation. Lis d'abord.

## Regarder avant de demander

Dans un projet existant, ou quand l'utilisateur a fourni du contexte :

1. Lis les fichiers concernés et ce à quoi ils se connectent.
2. Comprends comment la partie actuelle fonctionne.
3. Identifie ce que le changement toucherait.

Si tu peux expliquer l'existant et l'impact en quelques phrases, tu es prêt à poser une question utile. Sinon, continue de lire.

## La conversation

- **Une question à la fois** quand la réponse précédente change la suivante.
- **Une question ouverte** pour comprendre le pourquoi, sans proposition de réponses.
- **Des options concrètes** quand le pourquoi est clair : présente chaque approche avec ce qu'elle échange, et dis laquelle tu choisirais.
- Si l'utilisateur dit « fais au mieux » ou « propose », propose quelque chose de concret, pas une liste.

Tu n'as pas besoin de citer ce skill. Tu n'as pas besoin d'annoncer la méthode.

## Tailles de travail

**Petit** (un fichier, comportement évident) : accord verbal dans la conversation, puis implémentation. Pas de document.

**Moyen** (plusieurs fichiers, comportement nouveau) : échange court, puis une note de design de quelques lignes dans `PROJECT.md` ou `docs/`.

**Important** (architecture, sécurité, refonte) : design court dans `docs/design/` à partir de `references/design.template.md`, validé avant planification.

## Le pas-à-pas

1. Écris le design (court ou complet selon la taille).
2. Fais-le valider explicitement. « Ça te va ? » suffit pour un petit.
3. Enregistre les décisions structurantes.
4. Charge `writing-specs` pour formaliser le quoi et les critères d'acceptation, puis `writing-plans` si le travail dépasse une tâche simple.

## Ce que tu ne fais pas

- Proposer une architecture avant d'avoir compris le problème.
- Poser dix questions pour couvrir ton incertitude.
- Confondre « l'utilisateur a dit oui » et « l'utilisateur a compris ».
- Commencer à coder pendant la clarification.
