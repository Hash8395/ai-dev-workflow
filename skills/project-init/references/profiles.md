# Profils de projet

Un profil est un indice pour proposer une structure crédible. Ce n'est ni une stack imposée, ni un choix définitif.

Choisis un profil seulement si le brief ou le code le rendent évident. Sinon, reste générique et laisse la première tâche de développement trancher.

## Web / API

Signaux : interface utilisateur, endpoints, base de données, authentification, déploiement HTTP.

Structure indicative :

```text
.
├── PROJECT.md
├── AGENTS.md
├── README.md
├── docs/
└── src/            # créé à la première tâche, pas à l'init
```

Points de vigilance : validation des entrées, secrets côté serveur uniquement, CORS, permissions, dépendances front.

## Automatisation / Domotique

Signaux : scripts Python ou Bash, Ansible, Docker, Home Assistant, tâches planifiées.

Structure indicative :

```text
.
├── PROJECT.md
├── AGENTS.md
├── README.md
├── scripts/
├── config/
└── docs/
```

Points de vigilance : idempotence, secrets dans des variables d'environnement, journalisation exploitable, rollback possible.

## Cybersécurité

Signaux : scanner, outil d'audit, parseur de résultats, exploitation contrôlée.

Structure indicative :

```text
.
├── PROJECT.md
├── AGENTS.md
├── README.md
├── scope.md        # périmètre autorisé, explicite
├── src/
└── docs/
```

Points de vigilance : périmètre écrit avant toute exécution, effets des scans documentés, résultats stockés sans fuite, aucune cible hors périmètre. Ce profil exige un `AGENTS.md` plus strict sur les commandes autorisées.

## CLI / Desktop

Signaux : outil local, application native, script installé sur une machine.

Structure indicative :

```text
.
├── PROJECT.md
├── AGENTS.md
├── README.md
├── src/
├── tests/
└── docs/
```

Points de vigilance : compatibilité OS, chemins, permissions de fichiers, distribution et mise à jour.

## Projet mixte ou incertain

Ne force pas un profil. Propose la structure minimale générique (`PROJECT.md`, `AGENTS.md`, `README.md`) et laisse le premier travail réel révéler les dossiers nécessaires.

Un dossier créé « au cas où » est un dossier qui restera vide.
