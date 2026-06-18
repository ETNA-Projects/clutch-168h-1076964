# Runbook de démonstration — Clutch

> Guide opérationnel pour installer, lancer et démontrer l'application Clutch.
> Dernière mise à jour : juin 2026.

---

## Table des matières

1. [Prérequis](#1-prérequis)
2. [Installation locale (développement)](#2-installation-locale-développement)
3. [Vérifications post-lancement](#3-vérifications-post-lancement)
4. [Scénario principal de démonstration](#4-scénario-principal-de-démonstration)
5. [Accès à la production](#5-accès-à-la-production)
6. [Plan B — Dégradé](#6-plan-b--dégradé)
7. [Dépannage](#7-dépannage)
8. [Commandes de référence](#8-commandes-de-référence)

---

## 1. Prérequis

### 1.1 Logiciels requis

| Outil                       | Version minimale        | Vérification             |
| --------------------------- | ----------------------- | ------------------------ |
| **Docker** + Docker Compose | 24+ / v2                | `docker compose version` |
| **Node.js**                 | 22 LTS                  | `node -v`                |
| **npm**                     | 10+                     | `npm -v`                 |
| **Git**                     | 2.40+                   | `git --version`          |
| **Navigateur**              | Chrome / Firefox récent | —                        |

> Python n'est **pas nécessaire** en local : le backend tourne dans Docker.

### 1.2 Accès requis

| Ressource                                                           | Nécessaire pour                |
| ------------------------------------------------------------------- | ------------------------------ |
| Compte **Supabase** (clés `SUPABASE_URL`, `ANON_KEY`, `JWT_SECRET`) | Authentification               |
| Clé API **Liquipedia**                                              | Ingestion des données (worker) |
| Accès VPN ETNA (optionnel)                                          | Déploiement VPS prod           |

### 1.3 Fichiers d'environnement à créer

**Backend** — `clutch-backend/.env` :

```env
DATABASE_URL=postgresql+psycopg://clutch:clutch@db:5432/clutch
SUPABASE_URL=https://xxxx.supabase.co
SUPABASE_ANON_KEY=eyJ...
SUPABASE_JWT_SECRET=your-jwt-secret
LIQUIPEDIA_API_KEY=your-api-key
LIQUIPEDIA_USER_AGENT="Clutch/1.0 (etna-student-project; contact@example.com)"
EWC_TOURNAMENTS={"val":"Valorant/Esports_World_Cup/2026","lol":"Leagueoflegends/Esports_World_Cup/2026"}
INGEST_INTERVAL_MINUTES=15
DISPLAY_TZ=Europe/Paris
CORS_ORIGINS=["http://localhost:5173"]
SCORING_INTERVAL_SECONDS=60
```

**Frontend** — `clutch-frontend/.env` :

```env
VITE_SUPABASE_URL=https://xxxx.supabase.co
VITE_SUPABASE_ANON_KEY=eyJ...
```

> Le front en dev n'a **pas** de `VITE_API_URL` : Vite proxy `/api` vers `localhost:8000`.

---

## 2. Installation locale (développement)

### 2.1 Cloner le dépôt

```bash
git clone <url-repo> clutch
cd clutch
```

### 2.2 Lancer le backend (API + Worker + PostgreSQL)

```bash
cd clutch-backend
cp .env.example .env          # puis éditer avec vos clés
docker compose up -d --build
```

Trois conteneurs démarrent :
| Conteneur | Rôle | Port |
|---|---|---|
| `db` | PostgreSQL 16 | `localhost:5433` |
| `api` | FastAPI + Alembic migrations | `localhost:8000` |
| `worker` | Ingestion Liquipedia (toutes les 15 min) | — |

**Vérifier que l'API est prête :**

```bash
curl http://localhost:8000/games
# → doit retourner un JSON (peut être [] si le worker n'a pas encore tourné)
```

### 2.3 Lancer le frontend

```bash
cd ../clutch-frontend
npm install
npm run dev
```

Le front est accessible sur **http://localhost:5173**.

### 2.4 Générer les types API (optionnel)

```bash
npm run gen:api
# Génère src/api/generated/schema.ts depuis l'OpenAPI du backend
```

---

## 3. Vérifications post-lancement

| Vérification      | Commande / URL                                   | Résultat attendu                              |
| ----------------- | ------------------------------------------------ | --------------------------------------------- |
| API en ligne      | `curl http://localhost:8000/games`               | JSON array (17 jeux après ingestion)          |
| Swagger UI        | http://localhost:8000/docs                       | Interface Swagger opérationnelle              |
| Frontend en ligne | http://localhost:5173                            | Page de login Clutch                          |
| Logs du worker    | `docker compose logs -f worker`                  | `Ingestion cycle completed` toutes les 15 min |
| Base de données   | `docker compose exec db psql -U clutch -c "\dt"` | Tables `games`, `teams`, `matches`, etc.      |
| Conteneurs sains  | `docker compose ps`                              | Tous les services `Up (healthy)`              |

> **Note :** Le premier cycle d'ingestion peut prendre 2-3 minutes. Patienter avant de tester les matchs.

---

## 4. Scénario principal de démonstration

### Objectif

Démontrer le parcours complet d'un utilisateur : de l'inscription à la création d'un pronostic dans une ligue privée.

### Pré-requis démo

- Backend et frontend lancés (cf. §2)
- Au moins un cycle d'ingestion terminé (matchs visibles)
- Deux comptes de test créés (email/password via Supabase)

---

### Étape 1 — Inscription et onboarding

| Action                                                              | Résultat attendu                      |
| ------------------------------------------------------------------- | ------------------------------------- |
| Ouvrir http://localhost:5173 (ou https://clutch-esports.eu en prod) | Page de **login** affichée            |
| Cliquer **S'inscrire** → saisir email + mot de passe                | Compte créé sur Supabase              |
| **Onboarding** : sélectionner 2-3 jeux favoris                      | Jeux enregistrés dans les préférences |
| Arrivée sur la **page "Pour toi"**                                  | Matchs filtrés selon les favoris      |

### Étape 2 — Explorer le calendrier

| Action                                                | Résultat attendu                                  |
| ----------------------------------------------------- | ------------------------------------------------- |
| Naviguer vers **Calendrier**                          | Tous les matchs EWC affichés, triés par date      |
| Filtrer par **jeu** (ex : Valorant)                   | Seuls les matchs Valorant apparaissent            |
| Filtrer par **statut** (À venir / En cours / Terminé) | Filtrage correct                                  |
| Cliquer sur un **match**                              | Page détail : équipes, score, maps, veto, streams |

### Étape 3 — Consulter une équipe

| Action                                | Résultat attendu                                      |
| ------------------------------------- | ----------------------------------------------------- |
| Naviguer vers **Équipes**             | Liste de toutes les équipes avec logos                |
| Rechercher une équipe (ex : "Fnatic") | Résultat de recherche pertinent                       |
| Cliquer sur l'équipe                  | Fiche : roster (joueurs, rôle, pays), matchs associés |
| Ajouter l'équipe en **favori**        | Étoile remplie, équipe ajoutée aux favoris            |

### Étape 4 — Faire un pronostic

| Action                                                       | Résultat attendu                            |
| ------------------------------------------------------------ | ------------------------------------------- |
| Naviguer vers **Pronos**                                     | Liste des matchs à venir pronostiquables    |
| Sélectionner un match **à venir**                            | Formulaire de pronostic affiché             |
| Choisir le **vainqueur** + **score exact** (ex : 2-1 en BO3) | Validation du format BO                     |
| Confirmer le pronostic                                       | Prono enregistré, visible dans l'historique |

### Étape 5 — Créer une ligue privée

| Action                                             | Résultat attendu       |
| -------------------------------------------------- | ---------------------- |
| Naviguer vers **Ligues** → **Créer**               | Formulaire de création |
| Saisir un nom (ex : "Les Clutchers") + emoji 🎮    | Ligue créée            |
| (Optionnel) Restreindre à certains jeux            | Scope jeux appliqué    |
| **Code d'invitation** généré (format `CLTCH-XXXX`) | Code affiché, copiable |

### Étape 6 — Rejoindre avec un second compte

| Action                                                             | Résultat attendu                         |
| ------------------------------------------------------------------ | ---------------------------------------- |
| Ouvrir un **navigateur privé**, se connecter avec le **2e compte** | Connecté                                 |
| Naviguer vers **Ligues** → **Rejoindre**                           | Formulaire de saisie du code             |
| Saisir le code `CLTCH-XXXX`                                        | Rejoint la ligue                         |
| Voir le **classement de la ligue**                                 | Les 2 membres affichés avec leurs points |

### Étape 7 — Scoring et classement (si match terminé disponible)

| Action                                | Résultat attendu                                          |
| ------------------------------------- | --------------------------------------------------------- |
| Naviguer vers **Classement global**   | Leaderboard trié par points décroissants                  |
| Consulter l'**historique des pronos** | Pronos scorés : 25 pts (exact), 10 pts (vainqueur), 0 pts |
| Comparer dans la **ligue**            | Classement intra-groupe cohérent                          |

---

## 5. Accès à la production

| Composant         | URL                                 |
| ----------------- | ----------------------------------- |
| **Frontend PWA**  | https://clutch-esports.eu           |
| **API (Swagger)** | https://api.clutch-esports.eu/docs  |
| **API (JSON)**    | https://api.clutch-esports.eu/games |

La prod est déployée automatiquement :

- **Frontend** : push sur `main` → GitHub → Cloudflare Pages rebuild
- **Backend** : push sur `main` → GitLab CI → `docker compose up -d --build` sur le VPS

---

## 6. Plan B — Dégradé

| Problème                               | Plan B                                                                                                                                    |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **VPS inaccessible** (VPN ETNA down)   | Montrer la version de **prod** : https://clutch-esports.eu                                                                                |
| **Prod inaccessible**                  | Lancer l'app **en local** (§2), le worker seed les données en ~3 min                                                                      |
| **Liquipedia API down**                | L'app fonctionne avec les **données déjà en base** (cache implicite). Utiliser le script `seed_demo.py` pour générer des matchs de test   |
| **Supabase Auth down**                 | Peu probable (SLA 99.9%). Montrer les **screenshots de l'app** et les **routes Swagger** (non authentifiées pour le catalog)              |
| **Pas d'internet du tout**             | Présenter depuis les **captures d'écran** + le **code source** + le **Swagger UI** en mode local (routes catalog)                         |
| **Le worker n'a pas encore ingéré**    | Exécuter manuellement : `docker compose exec worker python -m ingestion.worker` puis attendre ~2 min                                      |
| **Match sans prono pour démo scoring** | Utiliser `seed_future_matches.py` pour créer des matchs upcoming, faire les pronos, puis modifier manuellement un match en `done` en base |

### Commande de seed rapide (démonstration)

```bash
# Depuis clutch-backend/
docker compose exec api python -m ingestion.seed_demo
```

---

## 7. Dépannage

| Symptôme                                     | Diagnostic                              | Solution                                                                             |
| -------------------------------------------- | --------------------------------------- | ------------------------------------------------------------------------------------ |
| `connection refused` sur `:8000`             | API pas démarrée                        | `docker compose up -d --build` → vérifier les logs `docker compose logs api`         |
| `401 Unauthorized` sur les routes `/me`      | JWT invalide ou expiré                  | Se reconnecter côté front. Vérifier `SUPABASE_JWT_SECRET` dans `.env`                |
| Aucun match affiché                          | Worker pas encore passé                 | `docker compose logs worker` — attendre le premier cycle ou relancer manuellement    |
| `429 Too Many Requests` dans les logs worker | Rate limit Liquipedia (60 req/h)        | Normal, le worker reprendra au cycle suivant. Ne pas relancer manuellement           |
| Erreur `alembic` au démarrage                | Migration échouée                       | `docker compose exec api alembic history` → vérifier l'état. `alembic upgrade head`  |
| Front : page blanche                         | Build TS cassé                          | `npm run build` → corriger les erreurs TypeScript                                    |
| Logos équipes manquants                      | Enrichissement progressif (8 teams/run) | Patienter quelques cycles. L'enrichissement est budgété pour respecter le rate limit |
| CORS error dans le navigateur                | `CORS_ORIGINS` mal configuré            | Vérifier que `http://localhost:5173` est dans la variable (avec les guillemets JSON) |

---

## 8. Commandes de référence

### Backend (Docker)

```bash
# Démarrer tout
docker compose up -d --build

# Voir les logs en temps réel
docker compose logs -f api
docker compose logs -f worker

# Redémarrer un service
docker compose restart api

# Accéder à la base de données
docker compose exec db psql -U clutch

# Lancer les migrations manuellement
docker compose exec api alembic upgrade head

# Lancer les tests
docker compose exec api pip install -e ".[dev]" && pytest

# Arrêter tout
docker compose down

# Arrêter et supprimer les données
docker compose down -v
```

### Frontend

```bash
# Installer les dépendances
npm install

# Lancer en dev
npm run dev

# Build de production
npm run build

# Lint
npm run lint

# Régénérer les types API
npm run gen:api
```

### Production (VPS)

```bash
# Se connecter au VPS
ssh chape_m@172.16.248.100

# Déployer
cd ~/group-1076817
git pull
docker compose -f docker-compose.prod.yml -f docker-compose.tunnel.yml up -d --build
docker image prune -f

# Vérifier l'état
docker compose -f docker-compose.prod.yml ps
docker compose -f docker-compose.prod.yml logs -f api --tail=50
```

---

_Runbook rédigé dans le cadre du volet 168h — SDC ETNA 2026._
