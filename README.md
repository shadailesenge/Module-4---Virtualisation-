# Module 4 — Laboratoire de virtualisation hétérogène

> Documentation d'un laboratoire pédagogique multi-hyperviseurs : VMware ESXi, Hyper-V, VMware Workstation, Oracle VirtualBox et Proxmox VE imbriqué. Projet associé à la formation Réseaux & Cybersécurité de Kadea Academy.

**Auteur :** LESENGE NGANI SHADAI  
**Version documentaire :** 1.0  
**Source technique :** rapport Module 4 fourni avec le projet  
**État de validation de ce dépôt :** documentation structurée; les preuves brutes et résultats de recette ne sont pas inclus.

## Présentation

Le projet explore la coexistence de plateformes de virtualisation de types 1 et 2, l'accès à un socle ESXi avec stockage iSCSI, la virtualisation imbriquée et l'accès simultané d'apprenants à un laboratoire partagé. Le scénario de démonstration annoncé dans la publication LinkedIn est décrit séparément du plan d'adressage `10.10.x.0/24` du rapport technique : les deux sources ne décrivent pas une topologie identique et ne sont donc pas fusionnées en une architecture prétendument déployée.

La publication indique que l'accès simultané et les partages SMB ont fonctionné. Cette affirmation est conservée comme **résultat rapporté par l'auteur**, mais aucune capture de validation, journal ni configuration exportée n'a été fournie pour la vérifier indépendamment. Les exemples de commandes, d'adresses et de tests sont des références à adapter; ils ne constituent pas des résultats d'exécution.

## Ce que contient le dépôt

- [Périmètre, sources et statut des affirmations](docs/01-perimetre-et-sources.md)
- [Architecture et deux vues non fusionnées](docs/02-architecture.md)
- [Inventaire et matrice des hyperviseurs](docs/03-inventaire-hyperviseurs.md)
- [Réseaux, adressage et stockage](docs/04-reseaux-et-stockage.md)
- [Procédures d'exploitation](docs/05-procedures-exploitation.md)
- [Plan de validation et recette](docs/06-plan-de-validation.md)
- [Sécurité et limites](docs/07-securite.md)
- [Dépannage et interactions entre hyperviseurs](docs/08-depannage.md)
- [Collecte et classement des preuves](docs/09-preuves.md)
- [Références de configuration](configs/README.md)
- [Scripts de collecte en lecture seule](scripts/README.md)
- [Rapport technique source](docs/sources/README.md)

## Architecture en bref

Le scénario partagé publiquement décrit un serveur ESXi dédié et un stockage iSCSI central, un PC hôte exécutant Hyper-V, VMware Workstation et VirtualBox, puis un Proxmox VE imbriqué dans VirtualBox. Le réseau pédagogique comprend un routeur 4G, un switch et un point d'accès Wi-Fi 6. Les détails et ambiguïtés de cette vue sont documentés dans [l'architecture](docs/02-architecture.md).

Le rapport technique décrit, lui, un plan de laboratoire de référence avec les sous-réseaux `10.10.10.0/24`, `10.10.20.0/24` et `10.10.30.0/24`, ainsi qu'un hôte Windows Server 2025 nommé `HOTE-LAB` pour le routage. Ce plan n'est pas présenté comme la configuration du scénario LinkedIn.

## Démarrage rapide

1. Lire [le périmètre et les sources](docs/01-perimetre-et-sources.md), puis choisir quelle vue correspond à l'environnement que vous documentez.
2. Remplacer les mentions « à confirmer » uniquement avec des informations relevées sur les équipements réels.
3. Vérifier les conflits d'adresses et séparer les réseaux de gestion, de stockage et des apprenants avant toute modification.
4. Lancer uniquement les scripts de collecte correspondant à l'hôte; ils sont conçus pour lire des informations et ne reconfigurent pas les hyperviseurs.
5. Exécuter les contrôles du [plan de validation](docs/06-plan-de-validation.md) et y consigner le verdict et les références de preuves.
6. Expurger les preuves avant publication et ne jamais téléverser secrets, sauvegardes, fichiers de VM ou données personnelles.

## État de validation

| Domaine | État dans ce dépôt |
|---|---|
| Description du scénario partagé | Transcrite depuis le post et l'infographie fournis |
| Plan réseau du rapport | Reproduit comme plan de référence, non fusionné au scénario |
| Installations et versions exactes | À relever sur l'environnement |
| Tests d'accès simultané / iSCSI / SMB | Rapportés dans le post, preuves à joindre |
| Recette technique indépendante | Non effectuée à partir des seuls documents fournis |
| Captures d'écran | Aucune capture d'exploitation fournie ou fabriquée |

## Arborescence

```text
.
├── README.md
├── README_EN.md
├── .gitignore
├── configs/                   # Exemples explicitement non exécutables par défaut
├── docs/                      # Dossier, architecture, exploitation, validation, sécurité
│   └── sources/               # Rapport original fourni
├── evidence/                  # Instructions; aucune preuve d'exécution incluse
└── scripts/                   # Collecteurs locaux en lecture seule
```

## Publication et licence

Ce dépôt ne contient pas de licence de réutilisation : le titulaire doit en choisir une s'il souhaite autoriser la redistribution. Voir les [consignes de publication sécurisée](docs/07-securite.md). Le rapport source est fourni pour traçabilité; les documents de ce dépôt apportent une mise en forme documentaire et distinguent explicitement les faits des éléments à vérifier.
