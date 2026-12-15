# Biathlon Arena

Une fantasy league pour les fans de biathlon. Crée une ligue privée avec tes amis, choisis tes athlètes avant chaque course et gagne des points à partir des résultats réels.

> **Statut :** en cours de développement. Ce README décrit la configuration cible et sera mis à jour au fil du projet.

## Fonctionnalités

- Ligues privées avec code d'invitation
- Choix des athlètes (picks) pour chaque course, verrouillés automatiquement à l'heure de départ
- Calcul automatique des points à partir des données officielles (classement et précision au tir)
- Classements de ligue par course et par saison
- Profil du joueur avec statistiques et badges
- Application web progressive (PWA) installable, utilisable sur iOS et Android sans passer par un magasin d'applications

## Stack technique

| Domaine | Choix |
| --- | --- |
| Framework | Next.js (interface et route handlers de l'API) |
| Langage | TypeScript |
| Base de données | PostgreSQL (hébergée sur Neon) |
| ORM | Prisma |
| Authentification | Better Auth |
| Formulaires et validation | React Hook Form, Zod |
| Dates | date-fns (toutes les dates sont stockées en UTC) |
| PWA | Serwist (service worker et manifest) |
| Tests | Vitest |
| Lint et formatage | ESLint, Prettier |
| CI | GitHub Actions |
| Hébergement | Vercel |
| Données de courses | API de l'IBU |

## Démarrage

### Prérequis

- Node.js, dans la version indiquée par `.nvmrc` (`nvm use` bascule dessus)
- Une base PostgreSQL (un projet [Neon](https://neon.com) gratuit convient très bien)
- Une clé d'API de l'IBU (voir [Source des données](#source-des-données))

### Installation

```bash
git clone https://github.com/OWNER/REPO.git
cd REPO
npm install
```

### Configuration

Copie le fichier d'exemple des variables d'environnement et renseigne tes propres valeurs :

```bash
cp .env.example .env
```

Les variables sont décrites dans `.env.example`. Ne committe jamais ton fichier `.env`.

### Base de données

```bash
npx prisma migrate dev
```

Cette commande applique les migrations sur ta base et génère le client Prisma. Tu peux ensuite charger des données de test avec le script de seed (quand il sera disponible).

### Lancer l'application

```bash
npm run dev
```

L'application est alors disponible sur http://localhost:3000.

## Scripts

| Commande | Description |
| --- | --- |
| `npm run dev` | Lance le serveur de développement |
| `npm run build` | Construit l'application pour la production |
| `npm run lint` | Lance ESLint |
| `npm run format` | Lance Prettier |
| `npm test` | Lance les tests Vitest |

## Structure du projet

```text
src/
  app/        # Pages Next.js et route handlers de l'API
  core/       # Logique métier pure (scoring, règles de verrouillage), entièrement testée
  lib/ibu/    # Client de l'API IBU et validation des données
  server/     # Services côté serveur et accès à la base
prisma/       # Schéma et migrations
docs/         # Règles du jeu et notes sur l'API
```

## Source des données

Les données de courses, d'athlètes et de résultats proviennent du service de données de l'Union internationale de biathlon (IBU), accessible avec une clé d'API personnelle. Elles sont copiées dans la base du projet par un import planifié, et leur utilisation est soumise aux conditions de l'IBU. Si la source est indisponible, les résultats peuvent être saisis manuellement depuis l'écran d'administration.

## Avertissement

Biathlon Arena est un projet indépendant. Il **n'est ni affilié à l'Union internationale de biathlon (IBU), ni approuvé ou parrainé par elle**. Les marques, noms et données appartiennent à leurs propriétaires respectifs.

## Contribuer

- `main` est protégée : les modifications passent par des branches courtes et des pull requests.
- Chaque pull request doit réussir la CI (lint, tests, build) avant d'être fusionnée.
- Les règles de scoring et de verrouillage vivent dans `src/core` et doivent être couvertes par des tests.

## Déploiement

L'application est déployée sur Vercel : `main` part en production et chaque pull request obtient un déploiement de prévisualisation. L'import des résultats est déclenché à intervalles réguliers par un workflow GitHub Actions qui appelle un endpoint protégé.

## Licence

© 2026 [Ton nom]. Tous droits réservés.

Ce code source ne peut être ni copié, ni modifié, ni redistribué sans autorisation écrite de l'auteur.
