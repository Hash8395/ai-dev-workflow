---
name: Project Init
description: À charger quand PROJECT.md manque ou que le dépôt est presque vide. Mène la découverte et génère le contexte durable.
metadata:
  opencode/autoinvoke: false
---

# Initialiser un projet

Objectif : transformer un dépôt vierge en projet cadré, sans coder l'application.

Tu produis du contexte et une structure minimale. Tu ne produis pas de fonctionnalités.

## Avant d'écrire

1. **Inspecter** : liste les fichiers, vérifie `git status`, cherche un `README.md`, un manifeste, une CI, un `PROJECT.md` existant.
2. **Détecter l'état** :
   - `PROJECT.md` absent et dépôt quasi vide → initialisation complète.
   - `PROJECT.md` présent → ne pas écraser. Propose une mise à jour et demande confirmation.
   - Du code existe déjà mais pas `PROJECT.md` → mode rattrapage : déduis le contexte du code, confirme avec l'utilisateur, ne réorganise rien sans accord.
3. **Ne rien écrire avant l'étape 6.** L'utilisateur doit avoir vu la proposition.

## Découverte

Pose les questions par blocs, pas en rafale. Utilise `references/questions.md` comme base.

- Commence par la langue de travail : **Français ou English ?** Une question binaire, pas une liste. Si le brief est déjà rédigé dans une langue, propose-la comme défaut.
- Ne demande jamais ce que le dépôt, la demande ou le brief fourni répondent déjà.
- Groupe les questions liées en une seule salve.
- Maximum 6 à 8 questions au total pour une V1. Au-delà, tu dilues l'attention.
- Si l'utilisateur répond « je ne sais pas », propose une option par défaut et note-la comme hypothèse.
- Si le brief fourni est déjà complet, ne pose que les questions dont la réponse change réellement ce que tu vas écrire.

## Proposition de structure

Déduis un profil avec `references/profiles.md`.

Le profil est un indice, pas une décision. Il sert à proposer une arborescence crédible, pas à imposer une stack.

Présente ensuite, en un seul bloc court :

1. Le profil supposé et pourquoi.
2. L'arborescence proposée, avec une ligne par dossier.
3. Les fichiers de contexte à générer.
4. Ce que tu ne vas pas créer, et pourquoi.

Attends la validation. Si l'utilisateur ne répond pas sur un détail non bloquant, choisis l'option la plus simple et signale-le.

## Génération

Une fois la structure validée :

1. **`PROJECT.md`** à partir de `references/PROJECT.template.md`. C'est le contexte durable : langue, problème, utilisateurs, périmètre, contraintes, définition de fini, décisions. Renseigne la section `## Langue` avec le choix de l'utilisateur.
2. **`AGENTS.md`** : remplis uniquement la section « Contexte projet » avec un résumé de 5 à 10 lignes. Ne duplique pas `PROJECT.md`.
3. **`README.md`** : remplace le README du template par un README de projet (nom, but, démarrage, structure). Si l'utilisateur veut garder une trace du template, mentionne-le en une ligne.
4. **`docs/plan.md`** : seulement si le projet a déjà un travail planifié. Sinon, ne le crée pas.
5. **`docs/`** : crée un document uniquement si une décision structurante le justifie (architecture, sécurité, ADR). Pas d'arborescence documentaire vide.

Si la langue est `English`, rédige les livrables des étapes 1 à 5 en anglais et traduis les titres du template. Le reste de `AGENTS.md` et les skills restent en français : ce sont des instructions internes.

Ne crée pas de `src/`, de `package.json`, de `pyproject.toml` ou de configuration de build à cette étape. C'est le travail de la première tâche de développement.

## Enregistrer les décisions

Toute réponse qui contraint la suite va dans `PROJECT.md`, section « Décisions ». Format court :

```text
- 2026-12-01 — Stack : Python + Click. Raison : outil CLI interne, pas de serveur.
```

Un choix structurant (architecture, sécurité, dépendance lourde) peut mériter un ADR dans `docs/decisions/`. Un seul fichier par décision, uniquement si quelqu'un pourrait se demander « pourquoi ce choix ? » plus tard.

## Rapport final

Termine par :

- ce qui a été créé, fichier par fichier ;
- les hypothèses prises faute de réponse ;
- la prochaine étape recommandée ;
- ce qui reste ouvert.

## Pièges

- Poser un questionnaire de 30 lignes : l'utilisateur décroche et les réponses sont creuses.
- Générer une arborescence complète « au cas où » : c'est de la dette silencieuse.
- Recopier le brief mot pour mot dans trois fichiers : une information, un endroit.
- Traduire les skills ou le reste de `AGENTS.md` : la langue choisie couvre les livrables et les réponses, pas les instructions internes.
- Coder la première fonctionnalité « pendant qu'on y est » : non. L'init s'arrête au contexte.
