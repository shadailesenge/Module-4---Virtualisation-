# Module 4 — Virtualisation avec VMware ESXi et Proxmox VE

Documentation de projet pour un environnement de virtualisation autour d'ESXi et de Proxmox VE.

> **Périmètre des sources disponibles :** le sujet fourni indique « Virtualisation ESXi / Proxmox ». Le détail de la maquette, les versions, les équipements, les configurations et les résultats ne sont pas inclus. Ce dépôt fournit une structure de documentation et un plan de validation; il ne prétend pas décrire une installation déjà réalisée.

## Objectifs

- Documenter l'environnement de virtualisation et les choix de conception.
- Décrire les hôtes, le stockage, les réseaux virtuels et les machines virtuelles réellement utilisés.
- Consigner les procédures et les vérifications effectuées, avec leurs preuves.
- Comparer ESXi et Proxmox VE si les deux plateformes font partie du projet.

Préciser dans la [fiche projet](docs/fiche-projet.md) si l'objectif est une comparaison, une migration, ou l'exploitation de l'une des plateformes. Ne pas supposer que les deux hyperviseurs sont installés sur le même matériel.

## Structure du dépôt

- [`docs/fiche-projet.md`](docs/fiche-projet.md) — contexte et informations à compléter.
- [`docs/architecture.md`](docs/architecture.md) — schéma logique et décisions d'architecture.
- [`docs/plan-de-validation.md`](docs/plan-de-validation.md) — contrôles et preuves à collecter.
- [`configs/README.md`](configs/README.md) — règles pour les exports et exemples de configuration.
- [`evidence/README.md`](evidence/README.md) — classement des captures et preuves.

## Démarrage

1. Compléter les versions et le périmètre du projet dans la fiche.
2. Décrire l'architecture réellement mise en place, sans publier d'adresses ou d'identifiants sensibles.
3. Ajouter les schémas, configurations expurgées et preuves dans les répertoires correspondants.
4. Exécuter le plan de validation sur l'environnement réel et renseigner les résultats.
5. Ajouter les limites, incidents et corrections effectivement observés.

## Sécurité et publication

- Ne jamais publier mots de passe, clés privées, jetons, fichiers `.env` ou sauvegardes contenant des secrets.
- Expurger les adresses et noms internes si leur publication n'est pas autorisée.
- Les fichiers de disques virtuels, images ISO et sauvegardes volumineuses ne sont pas destinés à être versionnés dans Git; utiliser un stockage autorisé ou Git LFS si le projet le requiert.
- Choisir et ajouter une licence avant d'autoriser la réutilisation du contenu.
