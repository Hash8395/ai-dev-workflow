---
name: Security Baseline
description: À charger pour toute tâche touchant à des secrets, des entrées externes, des dépendances, des permissions, du réseau, ou des données personnelles. Applique une sécurité proportionnée au risque.
---

# Socle de sécurité

La sécurité fait partie du travail, pas d'une étape finale. Sa profondeur suit le risque : une retouche de texte ne justifie pas un audit, une nouvelle route publique oui.

## Toujours

- **Secrets** : jamais dans le code, les logs, les fichiers versionnés ou un message. Utilise des variables d'environnement ou un gestionnaire de secrets. Vérifie `.gitignore` avant d'ajouter un fichier de configuration.
- **Entrées** : toute donnée externe est validée avant usage : type, taille, format, plage. Ne fais pas confiance à un client, un fichier ou une API amont.
- **Moindre privilège** : les scripts, les tokens et les agents n'ont que les droits nécessaires. Pas de `sudo` par confort, pas de jeton `admin` pour une lecture.
- **Dépendances** : une nouvelle dépendance se justifie, se vérifie (provenance, mainteneur, version épinglée) et s'annonce. Pas de paquet inconnu ajouté en passant.
- **Erreurs et logs** : pas de secret, de jeton, de donnée personnelle ni de chemin sensible. Un message d'erreur détaillé va dans les logs, pas dans la réponse à l'utilisateur.
- **Exposition** : vérifier les ports, les permissions de fichiers, les configurations par défaut et ce qui devient accessible publiquement.
- **Régressions** : un changement de sécurité mérite un test ou une vérification explicite.

## Niveaux

**Faible** — texte, style, documentation, refactor interne sans effet observable.
→ Vérifie seulement qu'aucun secret ni donnée sensible n'est ajouté.

**Moyen** — nouvelle entrée utilisateur, nouvelle dépendance, changement de configuration, route exposée.
→ Déroule la liste « Toujours » et note les risques dans le rapport.

**Élevé** — authentification, autorisation, données personnelles, réseau, suppression de données, code exécuté dynamiquement.
→ Design validé avant implémentation, tests de sécurité, revue explicite des chemins d'échec.

## Projets de cybersécurité

En plus du socle :

- **Périmètre écrit** avant toute exécution : cibles, autorisation, limites.
- **Effets maîtrisés** : un scan ou une exploitation peut modifier ou indisponibiliser une cible. Explique le risque avant d'agir.
- **Résultats protégés** : les sorties peuvent contenir des vulnérabilités ou des données sensibles. Stocke-les sans fuite, ne les colle pas dans un canal non sûr.
- **Pas de commande destructive** sans accord explicite.
- **Aucune cible hors périmètre**, même pour « tester ».

## Avant de conclure

- Liste les risques identifiés et ceux qui restent.
- Ne déclare pas « sécurisé ». Dis ce qui a été vérifié et ce qui ne l'a pas été.
- Si un risque dépasse le cadre de la tâche, signale-le sans le corriger d'office.

Ce skill complète `verification-before-completion`, il ne le remplace pas.
