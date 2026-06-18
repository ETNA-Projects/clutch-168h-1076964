# Charte Projet — Clutch

> Calendrier unifié & pronostics communautaires pour l'Esports World Cup 2026

---

## 1. Problème adressé

Les fans d'esports qui suivent l'**Esports World Cup 2026** font face à plusieurs frustrations :

- **Sources éclatées** : les informations sur les matchs sont dispersées entre Liquipedia, les sites officiels de chaque jeu, les réseaux sociaux et les plateformes de streaming. Aucune vue consolidée n'existe pour les 17 jeux du tournoi.
- **Aucun outil de pronostics accessible** : les solutions existantes sont orientées paris sportifs (mise d'argent réel) ou limitées à un seul jeu. Il n'existe pas d'alternative gratuite, sociale et multi-jeux pour jouer entre amis.
- **Perte de matchs** : sans calendrier filtrable et personnalisé, les fans ratent régulièrement des matchs de leurs équipes favorites faute de visibilité.

---

## 2. Utilisateur cible

| Critère                  | Description                                                                     |
| ------------------------ | ------------------------------------------------------------------------------- |
| **Profil**               | Fan d'esports, 18-30 ans, francophone                                           |
| **Contexte**             | Suit l'EWC 2026 (au moins 2-3 jeux), consomme du contenu esport quotidiennement |
| **Device**               | Smartphone (usage principal), desktop (secondaire)                              |
| **Besoin primaire**      | Savoir quand jouent ses équipes favorites, ne rien rater                        |
| **Besoin secondaire**    | Se mesurer à ses amis via des pronostics sans mise d'argent                     |
| **Compétence technique** | Faible à moyenne — l'outil doit être immédiatement utilisable                   |

---

## 3. Proposition de valeur

**Clutch** est une PWA mobile-first qui offre :

1. **Un calendrier unifié temps réel** des 17 jeux EWC 2026, filtrable par jeu, équipe, jour et statut (à venir / en cours / terminé).
2. **Un système de pronostics gratuit** : prédire le vainqueur et le score exact avant chaque match, avec scoring automatique (25 / 10 / 0 points).
3. **Des ligues privées** entre amis avec code d'invitation, classements dédiés et historique de matchs.
4. **Une page "Pour toi"** personnalisée selon les jeux et équipes favoris de l'utilisateur.

---

## 4. Hypothèses clés

| #   | Hypothèse                                                                                            | Risque si fausse                    | Mitigation                                                                          |
| --- | ---------------------------------------------------------------------------------------------------- | ----------------------------------- | ----------------------------------------------------------------------------------- |
| H1  | L'API Liquipedia (LPDB v3) reste disponible avec un quota de 60 req/h suffisant pour couvrir 17 jeux | Plus de données → app inutile       | Webhook Liquipedia pour ingestion ciblée ; cache agressif ; fallback seed statique  |
| H2  | Supabase Auth (tier gratuit) suffit pour l'authentification de la cible utilisateur (~500 users max) | Coûts imprévus ou limites atteintes | Migration possible vers auth auto-hébergée (JWT standard)                           |
| H3  | Le format PWA mobile-first satisfait les utilisateurs sans app native                                | Adoption faible                     | Le PWA est installable, fonctionne offline, et évite le frein du store              |
| H4  | Le scoring 25/10/0 pts avec streaks est assez motivant pour engager les utilisateurs                 | Désengagement                       | Itération possible sur le barème ; ajout de badges/achievements en v2               |
| H5  | Les données Liquipedia sont suffisamment complètes et à jour pour l'EWC                              | Données manquantes ou en retard     | Enrichissement progressif (rosters, logos) ; debounce webhook pour quasi temps réel |

---

## 5. Périmètre fonctionnel (IN)

### 5.1 Catalogue & Calendrier

- Affichage des **17 jeux** EWC 2026 avec identité visuelle (logo, background)
- Liste des **équipes** avec fiche détaillée (roster, pays, logo)
- **Calendrier des matchs** : filtres par jeu, équipe, jour, statut, recherche texte
- **Détail match** : scores, scores par map, veto, streams, statistiques spécifiques au jeu
- Détection automatique du statut **upcoming / live / done**

### 5.2 Pronostics

- Pronostiquer le **vainqueur** d'un match avant son début
- Pronostiquer le **score exact** (validation BO1 / BO3 / BO5)
- **Scoring automatique** toutes les 60 secondes :
  - 25 pts → score exact
  - 10 pts → bon vainqueur
  - 0 pts → mauvais pronostic
- Suivi du **streak** (série de pronos corrects consécutifs)
- Historique des pronos scorés

### 5.3 Communauté & Ligues

- **Classement global** (leaderboard par points)
- Création de **ligues privées** (nom, emoji, scope jeux optionnel)
- Système de **code d'invitation** (format `CLTCH-XXXX`)
- Classement intra-ligue
- Historique des matchs terminés par ligue
- Gestion : quitter, supprimer (admin), expulser un membre

### 5.4 Personnalisation

- **Favoris** : jeux et équipes favoris
- **Page "Pour toi"** : flux personnalisé basé sur les favoris
- Profil utilisateur : pseudo personnalisable, rang, streak

### 5.5 Technique

- **PWA installable** (service worker, mode standalone)
- **Ingestion automatique** toutes les 15 minutes depuis Liquipedia
- **Webhook** Liquipedia pour mise à jour quasi temps réel (debounce 30s)
- Authentification via **Supabase** (email/password + Google OAuth)
- Attribution **CC-BY-SA 3.0** Liquipedia sur chaque réponse API

---

## 6. Non-périmètre (OUT)

| Exclusion                        | Justification                                                      |
| -------------------------------- | ------------------------------------------------------------------ |
| Chat / messagerie intégrée       | Hors scope — les utilisateurs ont déjà Discord                     |
| Streaming vidéo intégré          | Complexité technique et droits ; on redirige vers les liens stream |
| Paris à argent réel              | Réglementation (ANJ), hors cible étudiante                         |
| Notifications push               | Complexité PWA push + infra ; reporté en v2                        |
| Multi-événement                  | Scope limité à EWC 2026 pour le sprint 168h                        |
| Back-office administrateur       | Gestion via scripts et accès DB direct                             |
| Application native (iOS/Android) | La PWA couvre le besoin mobile ; pas de budget store               |
| Modération de contenu            | Pas d'UGC textuel (pas de chat/commentaires)                       |
| Internationalisation (i18n)      | Interface en français uniquement pour la v1                        |
| Mode sombre dynamique            | Thème clair uniquement pour la v1                                  |

---

## 7. Stack technique retenue

| Couche                | Choix                                                                               | Justification                                                   |
| --------------------- | ----------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| **Frontend**          | React 19 · TypeScript · Vite 8 · Tailwind CSS v4 · TanStack Query · React Router v7 | Écosystème mature, DX rapide, PWA native via vite-plugin-pwa    |
| **Backend**           | FastAPI · Python 3.12+ · Pydantic v2 · SQLAlchemy 2 (async)                         | Typage fort, performances async, génération OpenAPI automatique |
| **Base de données**   | PostgreSQL 16 (self-hosted)                                                         | Robuste, JSON natif pour maps/streams/veto, volumes Docker      |
| **Auth**              | Supabase (JWT ES256/HS256)                                                          | Gratuit, SDK client React, vérification JWKS côté serveur       |
| **Ingestion**         | liquipydia (client Python) · APScheduler                                            | Abstraction propre de l'API Liquipedia, scheduling intégré      |
| **Hébergement front** | Cloudflare Pages                                                                    | Gratuit, CDN global, deploy auto sur push GitHub                |
| **Hébergement back**  | VPS Docker Compose + Cloudflare Tunnel                                              | Pas d'IP publique exposée, TLS géré par Cloudflare              |
| **CI/CD**             | GitLab CI (backend) · Cloudflare Pages (frontend)                                   | Lint (ruff) + tests (pytest) + deploy automatisé                |

---

## 8. Contraintes

- **Temps** : sprint de 168 heures (7 jours)
- **Équipe** : projet étudiant ETNA (effectif réduit)
- **Budget** : 0 € (services gratuits ou déjà disponibles)
- **Rate limit Liquipedia** : 60 requêtes/heure max — impose un worker unique et un enrichissement progressif
- **Licence données** : CC-BY-SA 3.0 — attribution obligatoire sur chaque réponse
- **RGPD** : données personnelles minimales (email Supabase + pseudo choisi), pas de tracking, pas de revente

---

## 9. Critères de succès

| Critère                  | Seuil minimum                                               |
| ------------------------ | ----------------------------------------------------------- |
| Calendrier fonctionnel   | 17 jeux affichés, matchs mis à jour automatiquement         |
| Pronostics opérationnels | Création + scoring automatique sans intervention manuelle   |
| Ligues privées           | Création, invitation par code, classement intra-groupe      |
| Performance perçue       | Temps de chargement < 2s sur 4G mobile                      |
| Fiabilité données        | Écart < 5 min entre Liquipedia et Clutch (grâce au webhook) |
| PWA installable          | Lighthouse PWA score ≥ 90                                   |
| Zéro downtime deploy     | Docker Compose + healthchecks + Cloudflare Tunnel           |

---

## 10. Risques identifiés

| Risque                               | Impact   | Probabilité | Mitigation                                                       |
| ------------------------------------ | -------- | ----------- | ---------------------------------------------------------------- |
| Liquipedia API indisponible          | Critique | Faible      | Seed statique de secours, webhook comme source alternative       |
| Dépassement rate limit (60 req/h)    | Élevé    | Moyenne     | Requêtes multi-wiki pipées, enrichissement budgété (8 teams/run) |
| Supabase Auth down                   | Élevé    | Très faible | JWT vérifiable offline via clé publique cachée                   |
| Données incomplètes (rosters, logos) | Moyen    | Moyenne     | Enrichissement progressif, fallback visuels génériques           |
| Scope creep (168h)                   | Élevé    | Moyenne     | Non-périmètre explicite, priorisation stricte                    |
| Faible adoption utilisateur          | Moyen    | Moyenne     | PWA partageable par lien, onboarding guidé, ligues sociales      |

---

_Document rédigé dans le cadre du volet 168h — SDC ETNA 2026._
