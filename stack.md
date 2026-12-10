# Biathlon-Arena
The fantasy league for biathlon fans : Build your team. Hit your targets.

# Stack technique

## Socle
- **Framework** : Next.js (front + API via route handlers)
- **Langage** : TypeScript
- **Type d'appli** : PWA uniquement pour l'instant (service worker et manifest avec Serwist)

## Données
- **Base** : PostgreSQL hébergée sur Neon (offre gratuite)
- **ORM** : Prisma (SQL brut via `$queryRaw` pour les classements)
- **Client SQL** : DBeaver
- **Source des résultats** : API officielle de l'IBU
  - module `ibu-client` isolé, validation des réponses avec Zod
  - import idempotent, données copiées dans la base
  - plan B : saisie manuelle des résultats (écran admin)

## Authentification
- **Better Auth** (sessions en base via Prisma)

## Interface
- **React** (inclus dans Next.js)
- **Formulaires** : React Hook Form + Zod
- **Composants** : Radix (ou shadcn/ui), quand le besoin se confirme
- **Données côté client** : TanStack Query, si nécessaire
- **Graphiques** : Recharts, plus tard

## Qualité
- **Tests unitaires** : Vitest (priorité au moteur de scoring et au verrouillage)
- **Lint et format** : ESLint + Prettier
- **Dates** : date-fns (+ `date-fns-tz` pour l'affichage), stockage en UTC
- **CI** : GitHub Actions (lint, tests, build) sur chaque pull request

## Dépôt et déploiement
- **Dépôt** : GitHub, branche `main` protégée, branches courtes et pull requests
- **Suivi des tâches** : GitHub Projects
- **Hébergement** : Vercel (plan Hobby, usage personnel)
- **Imports planifiés** : workflow GitHub Actions `schedule` appelant un endpoint protégé par un secret
