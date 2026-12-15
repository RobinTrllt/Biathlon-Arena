# Biathlon Arena : backlog détaillé

Légende : **[MVP]** indispensable pour une première course jouable de bout en bout · **[Plus tard]** à planifier après le MVP

---

## Phase 0 : Préparation

### 0A. Organisation du projet
- [x] [MVP] Créer le projet GitHub Projects (vues tableau et table)
- [x] [MVP] Ajouter les champs personnalisés : Phase, Priorité, Taille
- [x] [MVP] Créer les labels : type (feature, bug, chore), zone (ui, api, data, infra), phase
- [ ] [MVP] Importer les tickets de ce backlog dans le projet
- [x] [Plus tard] Ajouter des modèles d'issue (bug, fonctionnalité)

### 0B. Accès et comptes
- [ ] [MVP] Demander la clé d'API à l'IBU
- [ ] [MVP] Lire les conditions d'utilisation de l'IBU et noter les contraintes (fréquence d'appel, usage autorisé, mentions obligatoires)
- [x] [MVP] Créer le compte Vercel
- [x] [MVP] Créer le compte Neon et un premier projet de base de données

### 0C. Identité et nom
- [ ] [MVP] Vérifier la disponibilité du domaine (.com, .app, .fr)
- [ ] [MVP] Consulter les bases de marques INPI et EUIPO pour « Biathlon Arena »
- [ ] [Plus tard] Réserver le domaine et les comptes de réseaux sociaux

### 0D. Hygiène du dépôt
- [x] [MVP] Ajouter `.gitignore` (dont `.env`)
- [x] [MVP] Ajouter `.env.example` avec les variables attendues, sans valeurs réelles
- [x] [MVP] Ajouter `.nvmrc` (version de Node)
- [x] [MVP] Rédiger le README : description, stack, installation, mention de non-affiliation à l'IBU
- [x] [Plus tard] Choisir une licence (ou la mention « tous droits réservés »)

---

## Phase 1 : Valider les données

### 1A. Exploration de l'API IBU
- [ ] [MVP] Tester l'API à la main (curl ou client HTTP) avec la clé
- [ ] [MVP] Explorer les saisons et les événements
- [ ] [MVP] Explorer les courses d'un événement
- [ ] [MVP] Explorer les résultats détaillés d'une course
- [ ] [MVP] Explorer les fiches athlètes
- [ ] [MVP] Documenter les endpoints utiles et les champs dans `docs/ibu-api.md`

### 1B. Scripts de récupération
- [ ] [MVP] Script : lister les athlètes d'une saison
- [ ] [MVP] Script : lister le calendrier (événements et courses)
- [ ] [MVP] Script : récupérer les résultats d'une course passée (rang, temps, tirs par série, fautes)
- [ ] [MVP] Script : récupérer la liste de départ d'une course à venir (si disponible)

### 1C. Validation et robustesse
- [ ] [MVP] Écrire les schémas Zod de chaque réponse
- [ ] [MVP] Lire les champs par leur nom, jamais par leur position
- [ ] [MVP] Gérer les erreurs HTTP, les délais d'attente et les nouvelles tentatives
- [ ] [MVP] Gérer les champs manquants ou inattendus (message d'erreur clair)
- [ ] [Plus tard] Respecter une limite de fréquence d'appel

### 1D. Jeux de données de test
- [ ] [MVP] Sauvegarder 3 à 5 courses réelles en fichiers JSON (fixtures)
- [ ] [MVP] Choisir des cas variés : course normale, abandon, disqualification, non-partant, égalité

### 1E. Analyse
- [ ] [MVP] Lister les données réellement disponibles
- [ ] [MVP] En déduire les règles de scoring réalisables
- [ ] [MVP] Noter les limites (données tardives, champs absents, délais de publication)

### 1F. Plan B
- [ ] [MVP] Définir le format de saisie manuelle des résultats (JSON ou CSV)
- [ ] [MVP] Écrire un script qui valide ce format avec Zod

---

## Phase 2 : Définir le jeu

### 2A. Mode de jeu et équipes
- [ ] [MVP] Choisir le mode : picks libres par course, budget ou draft
- [ ] [MVP] Fixer le nombre d'athlètes par équipe et par course
- [ ] [MVP] Décider des règles de réutilisation d'un athlète (limites, transferts)
- [ ] [MVP] Décider si un joueur peut modifier ses picks avant le verrouillage

### 2B. Disciplines et genres
- [ ] [MVP] Choisir les disciplines couvertes (sprint, poursuite, individuel, mass start, relais)
- [ ] [MVP] Décider du traitement hommes/femmes (équipes mixtes ou ligues séparées)
- [ ] [Plus tard] Décider de l'ajout des relais et des épreuves mixtes

### 2C. Verrouillage et calendrier
- [ ] [MVP] Définir l'instant de verrouillage (heure de départ de la course)
- [ ] [MVP] Traiter le cas de la poursuite, dont la liste de départ dépend du sprint
- [ ] [MVP] Définir le comportement si une course est reportée ou annulée

### 2D. Barème de points
- [ ] [MVP] Définir les points de classement
- [ ] [MVP] Définir les points liés aux tirs (réussis, fautes)
- [ ] [MVP] Décider d'éventuels bonus et malus
- [ ] [MVP] Décider de la prise en compte du temps de ski

### 2E. Cas particuliers
- [ ] [MVP] Traitement des abandons, non-partants et disqualifiés
- [ ] [MVP] Règle d'égalité dans les classements
- [ ] [MVP] Traitement d'un résultat corrigé après coup

### 2F. Ligues
- [ ] [MVP] Définir le fonctionnement : privées, code d'invitation, taille maximale
- [ ] [MVP] Définir les rôles : administrateur, membre
- [ ] [Plus tard] Décider d'ajouter des ligues publiques

### 2G. Simulation et documentation
- [ ] [MVP] Simuler le barème sur 2 ou 3 courses réelles (tableur)
- [ ] [MVP] Ajuster le barème selon les résultats de la simulation
- [ ] [MVP] Rédiger les règles complètes dans `docs/rules.md`
- [ ] [MVP] Rédiger une version courte des règles pour l'affichage dans l'appli

### 2H. Badges
- [ ] [Plus tard] Définir le catalogue des badges et leurs conditions d'obtention

---

## Phase 3 : Fondations techniques

### 3A. Projet et outillage
- [ ] [MVP] Initialiser Next.js avec TypeScript
- [ ] [MVP] Configurer ESLint
- [ ] [MVP] Configurer Prettier
- [ ] [MVP] Ajouter les scripts `lint`, `format`, `test`, `build`
- [ ] [MVP] Configurer Vitest et écrire un premier test d'exemple

### 3B. Structure et configuration
- [ ] [MVP] Définir la structure des dossiers (`core` pour la logique pure, `lib/ibu`, `server`, `app`)
- [ ] [MVP] Valider les variables d'environnement avec Zod au démarrage
- [ ] [MVP] Configurer les alias d'import TypeScript

### 3C. CI et protection de `main`
- [ ] [MVP] Ajouter le workflow CI GitHub Actions (lint, tests, build)
- [ ] [MVP] Vérifier que la CI passe sur une première pull request
- [ ] [MVP] Ajouter le check `ci` obligatoire dans la ruleset de `main`

### 3D. Base de données
- [ ] [MVP] Initialiser Prisma
- [ ] [MVP] Connecter Prisma à Neon
- [ ] [MVP] Activer les logs de requêtes SQL en développement
- [ ] [MVP] Connecter DBeaver à la base
- [ ] [MVP] Écrire un script de données de test (seed)

### 3E. Schéma de données
- [ ] [MVP] Modéliser l'utilisateur (étend les tables de Better Auth : pseudo, avatar, fuseau)
- [ ] [MVP] Modéliser l'athlète (identifiant IBU, nom, pays, genre)
- [ ] [MVP] Modéliser la course (identifiant IBU, discipline, genre, heure de départ en UTC, statut)
- [ ] [MVP] Modéliser le résultat de course (rang, temps, tirs, statut)
- [ ] [MVP] Modéliser la ligue et le membre de ligue (rôle)
- [ ] [MVP] Modéliser le pick (utilisateur, ligue, course, athlète)
- [ ] [MVP] Modéliser le score (par pick et par course)
- [ ] [MVP] Modéliser le journal d'import
- [ ] [MVP] Ajouter les contraintes d'unicité (un pick par utilisateur, ligue, course et athlète) et les index
- [ ] [MVP] Lancer la première migration et lire le SQL généré
- [ ] [Plus tard] Modéliser les badges et leur attribution

### 3F. Authentification
- [ ] [MVP] Installer et configurer Better Auth avec l'adaptateur Prisma
- [ ] [MVP] Choisir la méthode : email + mot de passe ou lien magique
- [ ] [MVP] Générer les tables Better Auth, migrer, lire le SQL
- [ ] [MVP] Configurer les cookies de session et la gestion des erreurs
- [ ] [MVP] Vérifier le comportement avec la version de Next.js utilisée
- [ ] [Plus tard] Ajouter une connexion avec Google ou GitHub

### 3G. Déploiement
- [ ] [MVP] Connecter le dépôt à Vercel (production sur `main`, prévisualisation sur les pull requests)
- [ ] [MVP] Configurer les variables d'environnement sur Vercel
- [ ] [MVP] Vérifier le premier déploiement et la connexion à Neon
- [ ] [Plus tard] Créer une branche de base Neon pour les prévisualisations

---

## Phase 4 : Cœur métier

### 4A. Client IBU
- [ ] [MVP] Créer le module `ibu-client` (appels HTTP, clé d'API, délais d'attente)
- [ ] [MVP] Valider chaque réponse avec Zod
- [ ] [MVP] Convertir les données IBU vers les types de l'appli
- [ ] [MVP] Tester le client avec les fixtures

### 4B. Import des données
- [ ] [MVP] Importer les athlètes (upsert sur l'identifiant IBU)
- [ ] [MVP] Importer le calendrier (événements et courses, heures en UTC)
- [ ] [MVP] Importer les résultats d'une course
- [ ] [MVP] Garantir l'idempotence (relancer deux fois ne crée pas de doublons)
- [ ] [MVP] Enregistrer chaque import dans le journal (début, fin, statut, erreurs)
- [ ] [MVP] Créer l'endpoint protégé `/api/jobs/import` (secret dans un en-tête)
- [ ] [MVP] Implémenter l'import manuel de résultats (plan B)

### 4C. Moteur de scoring
- [ ] [MVP] Définir les types du moteur de scoring
- [ ] [MVP] Coder la règle des points de classement
- [ ] [MVP] Coder la règle des points de tirs
- [ ] [MVP] Coder les bonus et malus éventuels
- [ ] [MVP] Coder le traitement des abandons, non-partants et disqualifiés
- [ ] [MVP] Tester le barème sur les fixtures (cas normaux et cas limites)
- [ ] [MVP] Calculer et enregistrer les scores après un import (idempotent, recalculable)

### 4D. Verrouillage
- [ ] [MVP] Coder `isLocked(course, maintenant)` en fonction pure
- [ ] [MVP] Tester les cas limites (une seconde avant, au départ, après)
- [ ] [MVP] Gérer le report ou l'annulation d'une course

### 4E. Classements
- [ ] [MVP] Écrire la requête de classement d'une ligue (SQL avec `RANK()`)
- [ ] [MVP] Écrire le classement d'une ligue pour une course
- [ ] [MVP] Gérer les égalités
- [ ] [MVP] Tester les requêtes sur des données de test
- [ ] [Plus tard] Écrire le classement général de tous les joueurs
- [ ] [MVP] Gérer la correction d'un résultat (recalcul des scores concernés)

### 4F. Badges
- [ ] [Plus tard] Coder le moteur d'attribution des badges
- [ ] [Plus tard] Tester chaque règle d'attribution

### 4G. API (route handlers)
- [ ] [MVP] Courses : lister (à venir, passées) et obtenir une course
- [ ] [MVP] Athlètes : lister, rechercher, obtenir une fiche
- [ ] [MVP] Ligues : créer, lire, rejoindre par code, quitter
- [ ] [MVP] Picks : enregistrer et modifier, avec refus côté serveur après le verrouillage
- [ ] [MVP] Classements : ligue, course, saison
- [ ] [MVP] Profil : lire et modifier
- [ ] [MVP] Valider toutes les entrées avec Zod
- [ ] [MVP] Contrôler les droits (connecté, membre de la ligue, administrateur)
- [ ] [MVP] Normaliser le format des erreurs

---

## Phase 5 : Application

### 5A. Fondations de l'interface
- [ ] [MVP] Choisir l'identité visuelle : palette, typographie, logo Biathlon Arena, icônes
- [ ] [MVP] Mettre en place le système de style (Tailwind si shadcn/ui, sinon CSS Modules) et les tokens (couleurs, espacements, rayons)
- [ ] [MVP] Mettre en place le mode clair/sombre
- [ ] [MVP] Créer une page interne `/design` qui liste tous les composants (catalogue maison)

### 5B. Composants de base
- [ ] [MVP] Button
- [ ] [MVP] Input, Select, Checkbox, Switch
- [ ] [MVP] FormField (label, aide, message d'erreur) branché sur React Hook Form
- [ ] [MVP] Card
- [ ] [MVP] Badge (étiquette) et Avatar
- [ ] [MVP] Tabs
- [ ] [MVP] Dialog et ConfirmDialog
- [ ] [MVP] DropdownMenu
- [ ] [MVP] Tooltip
- [ ] [MVP] Toast (notifications)
- [ ] [MVP] Skeleton et Spinner
- [ ] [MVP] EmptyState et ErrorState
- [ ] [MVP] Table (tri, version mobile en liste)
- [ ] [Plus tard] Pagination
- [ ] [MVP] Vérifier l'accessibilité de base (focus, contraste, labels)

### 5C. Composants métier
- [ ] [MVP] AthleteCard et AthleteAvatar (photo, drapeau, pays)
- [ ] [MVP] RaceCard et RaceStatusBadge (à venir, verrouillée, en cours, terminée)
- [ ] [MVP] Countdown (compte à rebours avant verrouillage)
- [ ] [MVP] PickSlot (emplacement d'athlète choisi, vide ou rempli)
- [ ] [MVP] LeagueCard
- [ ] [MVP] StandingsRow et StandingsTable
- [ ] [MVP] PointsBreakdown (détail des points d'un joueur sur une course)
- [ ] [MVP] StatTile (chiffre clé)
- [ ] [Plus tard] BadgeIcon et BadgeCard

### 5D. Navigation et structure
- [ ] [MVP] Créer le layout racine (métadonnées, thème, polices)
- [ ] [MVP] Navigation mobile : barre d'onglets en bas (Accueil, Courses, Classements, Profil)
- [ ] [MVP] Navigation desktop : barre latérale ou en-tête
- [ ] [MVP] Menu utilisateur (profil, paramètres, déconnexion)
- [ ] [MVP] Gérer l'état actif des liens
- [ ] [MVP] Protéger les pages privées et rediriger les visiteurs non connectés
- [ ] [MVP] Gérer les marges de sécurité iOS (encoche, barre d'accueil)
- [ ] [MVP] Créer les pages 404, erreur globale et écran de chargement

### 5E. Authentification et accueil du joueur
- [ ] [MVP] Page d'accueil publique (présentation, boutons d'inscription et de connexion, mention de non-affiliation à l'IBU)
- [ ] [MVP] Page d'inscription
- [ ] [MVP] Page de connexion
- [ ] [MVP] Déconnexion
- [ ] [Plus tard] Réinitialisation du mot de passe et vérification de l'email (nécessite un service d'envoi d'emails)
- [ ] [MVP] Parcours de première connexion : choisir un pseudo et un avatar, puis créer ou rejoindre une ligue

### 5F. Page Accueil (tableau de bord)
- [ ] [MVP] Bloc « Prochaine course » avec compte à rebours
- [ ] [MVP] Bloc « Mes picks » avec état (à faire, enregistrés, verrouillés) et bouton d'action
- [ ] [MVP] Bloc « Mes ligues » avec ma position dans chacune
- [ ] [MVP] Bloc « Dernière course » avec les points gagnés
- [ ] [MVP] États vides (aucune ligue, aucun pick)
- [ ] [Plus tard] Fil d'activité des ligues

### 5G. Pages Courses
- [ ] [MVP] Liste des courses : à venir et passées, filtres par discipline et par genre
- [ ] [MVP] Détail d'une course : informations, lieu, heure locale de l'utilisateur, statut
- [ ] [MVP] Détail d'une course : liste de départ
- [ ] [MVP] Détail d'une course : mes picks et résultat du joueur
- [ ] [MVP] Détail d'une course : résultats officiels et points
- [ ] [MVP] Écran de sélection des picks : recherche, filtres, tri des athlètes
- [ ] [MVP] Écran de sélection des picks : validation, confirmation et erreurs renvoyées par le serveur
- [ ] [MVP] Écran de sélection des picks : état verrouillé en lecture seule

### 5H. Pages Athlètes
- [ ] [Plus tard] Liste et recherche des athlètes
- [ ] [Plus tard] Fiche athlète : résultats récents, pourcentage de tirs réussis
- [ ] [Plus tard] Graphiques de forme avec Recharts

### 5I. Pages Ligues
- [ ] [MVP] Liste de mes ligues
- [ ] [MVP] Création d'une ligue (nom, règles affichées)
- [ ] [MVP] Rejoindre une ligue par code ou lien d'invitation
- [ ] [MVP] Détail d'une ligue : classement, membres
- [ ] [MVP] Gestion de la ligue pour l'administrateur : renommer, régénérer le code, retirer un membre
- [ ] [MVP] Quitter une ligue
- [ ] [Plus tard] Suppression d'une ligue

### 5J. Pages Classements
- [ ] [MVP] Classement d'une ligue pour la saison
- [ ] [MVP] Classement d'une ligue pour une course
- [ ] [MVP] Détail des points d'un joueur au clic sur sa ligne
- [ ] [Plus tard] Classement général de tous les joueurs
- [ ] [Plus tard] Évolution du classement au fil de la saison (graphique)

### 5K. Page Mon profil
- [ ] [MVP] En-tête : avatar, pseudo, date d'inscription
- [ ] [MVP] Statistiques : courses jouées, meilleur score, rang moyen
- [ ] [MVP] Historique de mes picks et de mes points par course
- [ ] [Plus tard] Catalogue des badges (récompenses à définir : première participation, meilleur score d'une course, série de courses jouées, etc.)
- [ ] [Plus tard] Grille des badges (obtenus et à débloquer) et détail au clic
- [ ] [Plus tard] Notification de déblocage d'un badge
- [ ] [Plus tard] Graphiques de progression avec Recharts

### 5L. Page Paramètres
- [ ] [MVP] Compte : modifier pseudo et avatar
- [ ] [MVP] Compte : modifier email et mot de passe
- [ ] [MVP] Préférences : thème clair, sombre ou automatique
- [ ] [MVP] Préférences : fuseau horaire d'affichage
- [ ] [Plus tard] Notifications : activer et configurer les rappels
- [ ] [MVP] Données personnelles : supprimer mon compte
- [ ] [Plus tard] Données personnelles : exporter mes données
- [ ] [MVP] À propos : version, mentions légales, non-affiliation à l'IBU

### 5M. Administration
- [ ] [MVP] Écran de saisie ou de correction manuelle des résultats
- [ ] [MVP] Bouton de relance d'un import
- [ ] [MVP] Consultation du journal d'import
- [ ] [MVP] Bouton de recalcul des scores d'une course
- [ ] [MVP] Restreindre l'accès aux administrateurs

### 5N. Pages légales
- [ ] [MVP] Mentions légales
- [ ] [MVP] Politique de confidentialité (données collectées, durée de conservation, droits RGPD)

### 5O. Finition de l'interface
- [ ] [MVP] Vérifier états de chargement, d'erreur et vides sur chaque page
- [ ] [MVP] Vérifier l'affichage sur petit écran de téléphone, tablette et ordinateur
- [ ] [MVP] Vérifier les textes, les libellés et les dates affichées dans le fuseau de l'utilisateur

---

## Phase 6 : Automatisation et PWA

### 6A. Imports planifiés
- [ ] [MVP] Créer le workflow GitHub Actions planifié qui appelle `/api/jobs/import`
- [ ] [MVP] Stocker le secret de l'endpoint dans les secrets GitHub et Vercel
- [ ] [MVP] Définir la fréquence d'import (plus fréquente les week-ends de course)
- [ ] [MVP] Permettre le déclenchement manuel du workflow
- [ ] [MVP] Ajouter une alerte simple en cas d'échec d'import
- [ ] [MVP] Déclencher le recalcul des scores après un import réussi

### 6B. Manifest et icônes
- [ ] [MVP] Créer le manifest (nom, nom court, description, couleurs, `display: standalone`)
- [ ] [MVP] Créer les icônes (192, 512 et version « maskable »)
- [ ] [MVP] Ajouter l'icône pour l'écran d'accueil iOS
- [ ] [MVP] Configurer la couleur de thème et l'écran de démarrage

### 6C. Service worker et cache
- [ ] [MVP] Installer et configurer Serwist
- [ ] [MVP] Définir la stratégie de cache (fichiers statiques, pages, données)
- [ ] [MVP] Ne jamais mettre en cache les pages sensibles ni les routes d'API d'écriture
- [ ] [MVP] Créer une page hors-ligne
- [ ] [MVP] Gérer la mise à jour du service worker (message « nouvelle version disponible »)

### 6D. Installation et appareils
- [ ] [Plus tard] Proposer l'installation de l'appli (invite sur Android, explication manuelle sur iOS)
- [ ] [MVP] Tester l'installation et le fonctionnement sur Android
- [ ] [MVP] Tester l'installation et le fonctionnement sur iOS
- [ ] [MVP] Vérifier le comportement hors connexion

### 6E. Qualité PWA
- [ ] [MVP] Lancer un audit Lighthouse
- [ ] [MVP] Corriger les points bloquants (performance, accessibilité, installabilité)

---

## Phase 7 : Finitions et lancement

### 7A. Test avec des amis
- [ ] [MVP] Inviter quelques amis pour un test réel sur une vraie course
- [ ] [MVP] Recueillir les retours
- [ ] [MVP] Créer les tickets correspondants dans le backlog

### 7B. Corrections
- [ ] [MVP] Corriger les bugs bloquants
- [ ] [MVP] Ajuster le barème de points si besoin
- [ ] [MVP] Améliorer les points de friction repérés

### 7C. Notifications push
- [ ] [Plus tard] Gérer l'abonnement aux notifications (demande de permission)
- [ ] [Plus tard] Rappel avant le verrouillage d'une course
- [ ] [Plus tard] Notification de résultats disponibles
- [ ] [Plus tard] Tester sur iOS (appli installée sur l'écran d'accueil)

### 7D. Statistiques
- [ ] [Plus tard] Statistiques de ligue avec Recharts
- [ ] [Plus tard] Statistiques personnelles détaillées
- [ ] [Plus tard] TanStack Query si le chargement des données le justifie

### 7E. Exploitation
- [ ] [Plus tard] Suivre les erreurs en production (journaux Vercel ou outil dédié)
- [ ] [Plus tard] Vérifier la stratégie de sauvegarde de la base
- [ ] [Plus tard] Revoir les limites des offres gratuites (Vercel, Neon, GitHub Actions)
- [ ] [Plus tard] Mettre à jour régulièrement les dépendances

### 7F. Évolutions
- [ ] [Plus tard] Réévaluer l'ajout de tests de bout en bout sur les parcours critiques
- [ ] [Plus tard] Réévaluer l'ouverture à des ligues publiques
- [ ] [Plus tard] Réévaluer une application mobile native