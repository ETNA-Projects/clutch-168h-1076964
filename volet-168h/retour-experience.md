# Retour d'expérience — Clutch

> Ce qui a été décidé, appris, coupé, stabilisé ou laissé en dette.
> Sprint 168h — 15-18 juin 2026.

---

## 1. Ce qui a été décidé

| Décision                                                                 | Moment        | Résultat                                                                         |
| ------------------------------------------------------------------------ | ------------- | -------------------------------------------------------------------------------- |
| Partir sur un monorepo (front + back ensemble)                           | J0 matin      | Gain de temps : un seul clone, un seul pipeline, partage des docs                |
| Supabase pour l'auth uniquement, PostgreSQL self-hosted pour les données | J0 matin      | Bonne décision — contrôle total, pas de vendor lock-in sur les données métier    |
| Séparer catalog (worker) et community (API) sans FK croisées             | J0 après-midi | Architecture propre, jamais eu de conflit entre ingestion et logique applicative |
| Cloudflare Tunnel au lieu d'ouvrir le port du VPS                        | J1 matin      | Aucun problème de sécurité réseau, mise en place en ~20 min                      |
| Utiliser un miroir GitLab → GitHub pour le front (Cloudflare Pages)      | J1 après-midi | Fonctionne parfaitement, deploy automatique des deux côtés                       |
| Couper les notifications push dès le jour 1                              | J0            | Nous a libéré du temps pour les ligues et le scoring                             |

---

## 2. Ce qui a été appris

| Apprentissage                                        | Contexte                                                                                                                                            |
| ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **L'API Liquipedia est très restrictive** (60 req/h) | On a dû concevoir un enrichissement progressif (8 teams max/cycle). Impossible de tout charger d'un coup — il faut penser budget dès le début       |
| **Les merges de migrations Alembic sont pénibles**   | 3 branches en parallèle = 3 heads à merger. On aurait dû coordonner les fichiers de migration dès le départ                                         |
| **Docker Compose healthchecks = indispensable**      | Sans le `pg_isready`, l'API crashait au démarrage car Postgres n'était pas prêt. 5 min de config qui évitent des heures de debug                    |
| **Le scoring automatique doit être idempotent**      | Bug jour 1 : les points étaient doublés quand le scheduler passait deux fois sur le même match. Corrigé avec un flag `scored` sur chaque prediction |
| **Le rate limit 429 de Liquipedia est silencieux**   | Pas d'erreur explicite au début, juste des réponses vides. On a ajouté un compteur de calls + détection du 429 pour stopper proprement              |
| **Les JWT Supabase expirent vite (1h)**              | Le front doit refresh le token silencieusement. Sans ça, les utilisateurs se retrouvaient déconnectés en pleine session                             |

---

## 3. Ce qui a été coupé en cours de route

| Feature initialement prévue                             | Raison de la coupe                                             | Impact                                                     |
| ------------------------------------------------------- | -------------------------------------------------------------- | ---------------------------------------------------------- |
| **Statistiques détaillées par joueur** (KDA, ACS, etc.) | Données trop incomplètes sur Liquipedia pour l'EWC             | Faible — les stats par map suffisent                       |
| **Système de badges/achievements**                      | Manque de temps jour 2, scoring de base suffisant pour la démo | Moyen — aurait amélioré l'engagement                       |
| **Recherche full-text avancée** (ElasticSearch)         | Over-engineering pour ~500 matchs                              | Nul — le `ILIKE` PostgreSQL suffit largement               |
| **Thème sombre**                                        | Le design a été refait 2 fois, pas le temps d'un 2e thème      | Faible — un seul thème cohérent vaut mieux que deux bâclés |
| **Page admin back-office**                              | CRUD direct en base + scripts suffisent pour 4 personnes       | Nul                                                        |

---

## 4. Ce qui a été stabilisé

| Composant                         | État de stabilité                                      | Preuve                                                       |
| --------------------------------- | ------------------------------------------------------ | ------------------------------------------------------------ |
| **Pipeline d'ingestion** (worker) | Stable — tourne en continu depuis J1 sans intervention | Logs propres, aucun crash en 48h de prod                     |
| **Scoring automatique**           | Stable après fix du doublon J1                         | Scores cohérents, flag `scored` empêche les recalculs        |
| **Auth Supabase (JWT)**           | Stable                                                 | Login/signup/Google fonctionnels, refresh token transparent  |
| **CI/CD (GitLab → VPS)**          | Stable                                                 | 12 déploiements réussis consécutifs sans rollback            |
| **Cloudflare Tunnel**             | Stable                                                 | Uptime 100% observé depuis la mise en place                  |
| **CRUD Groupes/Ligues**           | Stable                                                 | Création, invitation, classement, kick — aucun bug remonté   |
| **Calendrier + filtres**          | Stable                                                 | Filtres par jeu/équipe/jour/statut fonctionnent correctement |

---

## 5. Ce qui reste en dette technique

| Dette                                                           | Sévérité          | Effort estimé   | Plan                                                                                 |
| --------------------------------------------------------------- | ----------------- | --------------- | ------------------------------------------------------------------------------------ |
| **Tests auth cassés** (6 tests en 401 depuis migration JWT)     | Moyenne           | ~2h             | Réécrire `conftest.py` avec un override du dépendancy `get_current_user`             |
| **`allow_failure` sur les tests CI**                            | Moyenne           | 30 min          | Retirer une fois les tests corrigés                                                  |
| **Enrichissement logos incomplet** (~30% des équipes sans logo) | Basse             | Auto-résolution | Le worker enrichit 8 teams/cycle, convergera en ~2 jours                             |
| **Pas de tests frontend**                                       | Moyenne           | ~4h             | Ajouter Vitest + testing-library sur les composants critiques (PronoForm, MatchCard) |
| **Pas de monitoring/alerting**                                  | Basse             | ~1h             | Ajouter un healthcheck endpoint + UptimeRobot gratuit                                |
| **`prediction.match_id` sans FK**                               | Basse (by design) | —               | Choix assumé pour la séparation des domaines. Vérification logique dans le service   |
| **Pas de rate-limiting côté API**                               | Basse             | ~1h             | Ajouter `slowapi` si l'app est ouverte au public large                               |

---

## 6. Bilan personnel par membre

### Maxym

> "L'architecture Docker + Tunnel + CI/CD est celle que j'utilise en entreprise. Ça m'a pris 3h à mettre en place, mais ensuite tout le monde pouvait push et voir le résultat en prod en 2 min. Le choix Supabase Auth only est le bon — on n'a jamais eu de problème d'ownership des données."

### Luis

> "Le refactor UI a pris plus de temps que prévu parce que le design n'était pas figé au départ. La deuxième passe a été plus efficace. Les maquettes élaborées par Claude Design nous ont considérablement aidé à avoir plusieurs approche UX/UI et choisir la plus adapté. La gestion de projet avec le backlog structuré aide pour le développement, notamment avec un Trello partagé, pour suivre l'avancé des tâches de chacun."

### Jon

> "Le système de pronos était fun à développer. Le bug du double scoring m'a coûté 1h de debug — leçon : toujours mettre un flag d'idempotence. Les groupes avec code d'invitation marchent bien, le format CLTCH-XXXX est simple et mémorable à mon gôut."

### Thomas

> "Liquipedia est une mine d'or mais le rate limit à 60 req/h oblige à être malin. Le pattern multi-wiki (pipe-separated queries) divise les appels par 3. L'enrichissement progressif est frustrant au début (logos manquants) mais converge bien. Le webhook est très utiles et bien pensé : quasi temps réel sans exploser les quotas."

---

## 7. Ce qu'on referait / ne referait pas

| On referait                                       | On ne referait pas                                               |
| ------------------------------------------------- | ---------------------------------------------------------------- |
| Monorepo — simplicité du setup                    | Travailler sans maquettes UI définitives                         |
| Docker Compose dès le jour 0                      | Lancer 3 migrations en parallèle sans coordination               |
| Supabase Auth (rapide à intégrer)                 | Mettre `allow_failure` sur les tests "temporairement" — ça reste |
| Séparation catalog/community                      | Commencer l'UI avant que l'API soit stable (rewrite inutile)     |
| Cloudflare Tunnel (faible coût, sécurisé, 20 min) | —                                                                |
| PlantUML/Mermaid pour l'architecture              | —                                                                |

---

## 8. Suite envisageable (hors scope 168h)

Si le projet devait continuer :

1. Notifications push (Web Push API) pour les matchs favoris
2. Badges/achievements pour le scoring
3. Ouvrir à d'autres événements esports (pas seulement EWC)
4. Monitoring avec Sentry (erreurs) + UptimeRobot (disponibilité)

---

_Retour d'expérience rédigé dans le cadre du volet 168h — SDC ETNA 2026._
