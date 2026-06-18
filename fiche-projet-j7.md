# Fiche projet 168H - J-7

Cette fiche est à livrer 7 jours avant le lancement du 168H. Elle sert à
prévalider le sujet et à permettre l'itération avant `H0`.

Dans `SDC-168H`, **SDC** signifie aussi **Sac De Couchage**. Ce défi le mérite :
des dizaines de milliers de fans français de 16-25 ans vont vivre, **chez eux à
Paris cet été**, le plus gros événement esport de l'histoire — et personne ne
leur a encore donné l'outil simple pour ne rien rater. On a envie de le
construire, on connaît la culture, et on veut le défendre comme une vraie preuve
de maîtrise produit + technique.

---

## Identification

- **Nom du projet GPE :** _à compléter — nom de votre projet GPE de cursus_
- **Nom du défi technique 168H :** **CLUTCH** — le compagnon mobile de l'Esports World Cup Paris 2026
  _(noms alternatifs envisagés : ARENA, FRAGS, GG Paris ; « clutch » = action décisive en esport, terme compris par toute la cible FR)_
- **Configuration choisie :** Option C - Full freestyle _(défaut recommandé)_
  - Justification du choix : le défi est autonome, l'équipe se constitue librement autour d'un produit ambitieux mais cadré. **Bascule en Option A** si vous décidez de relier CLUTCH à votre projet GPE existant (ex. brique « événementiel / fan engagement » de ce GPE). Dans les deux cas, le volet GPE reste obligatoire (voir plus bas).
- **Équipe :** _à compléter (noms + GitHub/GitLab handles)_
- **Référent ou contact :** _à compléter_
- **Version de la fiche :** v0.1
- **Date de remise :** _à compléter (J-7)_

---

## Dossiers prévus

Le rendu distingue les deux volets dans l'arborescence.

- **Dossier racine prévu :** `168h/`
- **Dossier volet GPE / rayonnement :** `volet-gpe/`
- **Dossier volet sprint technique 168H :** `volet-168h/`
- **Références croisées prévues entre les deux volets :** l'affiche et le pitch GPE
  présentent CLUTCH (le produit du sprint) ; le `volet-168h/` référence en retour
  l'identité visuelle produite dans `volet-gpe/`. Lien explicite via un fichier
  `volet-168h/architecture/README.md` qui pointe vers les assets GPE.
- **Si les volets sont découplés, où l'expliquer :** s'ils le sont (Option C non
  reliée à un GPE existant), une note `volet-gpe/README.md` assume le découplage :
  le volet GPE valorise et fait rayonner CLUTCH lui-même comme objet de
  communication.

---

## Elevator pitch

> **Pour** les fans français d'esport de **16-25 ans** **qui** veulent vivre
> l'Esports World Cup Paris 2026 sans se perdre entre 25 tournois et 24 jeux
> étalés sur 7 semaines, **nous proposons CLUTCH**, une app mobile qui réunit en
> un seul endroit le **calendrier perso**, les **résultats en direct**, le suivi
> de **mes clubs** (Vitality, Karmine Corp, M8), des **pronostics gratuits**
> classés entre amis, et les **bons plans IRL** à Porte de Versailles — **afin
> de** transformer 7 semaines dispersées en une seule expérience fluide et
> addictive. **En 168h, nous le prouverons par** un démonstrateur jouable :
> calendrier filtrable → fiche match → prono → classement, avec notifs et liens
> directs vers les streams officiels.

---

## Volets du 168H

### Volet GPE / rayonnement

- **Projet GPE concerné :** _à compléter / ou « CLUTCH lui-même » si Option C découplée_
- **Affiche GPE prévue :** affiche au format/dimensions imposés, identité visuelle
  « néon / arène / nuit parisienne », codes esport assumés (cible 16-25).
- **Pitch court GPE prévu :** texte d'accroche < 60s qui vend CLUTCH comme « ton
  copilote pour l'EWC Paris ».
- **Éléments catalogue ou communication prévus :** mockups écrans, mini teaser
  vidéo (15-30s), QR code de test, 3 visuels réseaux sociaux verticaux.
- **Responsable du volet :** _à compléter (rôle Design / UX-GPE)_

### Volet sprint technique 168H

- **Défi technique choisi :** application mobile compagnon temps réel pour un
  événement multi-tournois, avec ingestion de données esport, notifications,
  module de pronostics gamifié et classements.
- **Option choisie :** C _(ou A — voir Identification)_
- **Lien avec le GPE :** direct (Option A) / aucun assumé (Option C). À trancher
  en équipe avant H0.
- **Si le sprint est découplé du GPE, justification :** le sprint produit un
  démonstrateur technique autonome ; le GPE en assure la mise en valeur.
- **Démonstrateur attendu :** app lançable (build Expo / PWA installable) montrant
  le parcours principal de bout en bout sur données réelles seedées.

---

## Problème et besoin

- **Problème adressé par le sprint technique :** l'EWC Paris 2026, c'est **25
  tournois sur 24 jeux, ~7 semaines, 3 à 4 jeux en parallèle chaque semaine**
  (du 6 juillet au 23 août). L'info est éclatée entre le site officiel, Liquipedia,
  Twitch, YouTube, X et les comptes de chaque club. Un fan n'a aujourd'hui aucun
  outil unique, mobile et léger, pour suivre *ce qui l'intéresse lui*.
- **Utilisateur ou public cible :** homme de 16-25 ans en France, déjà
  consommateur d'esport (joueur et/ou spectateur), à l'aise sur mobile, fan d'au
  moins un jeu/club, susceptible d'aller à Porte de Versailles ou de mater en
  ligne / en watch-party.
- **Contexte d'usage :** dans les transports, au bureau/cours, le soir, ou sur
  place dans l'arène — sessions courtes, mobile-first, besoin de notifs.
- **Situation insatisfaisante ou besoin mal couvert :** pas d'app compagnon
  centrée fan pour l'EWC (le site officiel n'est pas un vrai compagnon mobile
  personnalisé) ; l'utilisateur jongle entre 5+ sources et rate des matchs.
- **Impact concret du problème :** matchs ratés, frustration, faible sentiment
  d'appartenance, dispersion de l'attention → l'événement reste « lointain »
  alors qu'il se passe à 20 min de chez eux.
- **Pourquoi ce problème mérite 168h :** un événement réel, daté, massif et
  **local** ; une cible précise qu'on connaît ; un périmètre technique riche mais
  découpable ; une vraie tension produit (temps réel, perso, engagement) qui
  permet de prouver de l'excellence en 168h.

_Rappel : ce n'est pas « faire une app esport » (techno), c'est « rendre l'EWC
Paris suivable et vivable pour un fan FR » (situation à résoudre)._

---

## Valeur attendue

- **Ce que la solution apporte :** une seule app pour suivre *son* EWC — son
  calendrier, ses clubs, ses pronos, ses bons plans — au lieu de 5 onglets.
- **Ce qui sera observable en fin de 168H :** un parcours complet jouable
  (onboarding → favoris → calendrier filtré → fiche match → prono → classement),
  des notifications fonctionnelles, des liens streams, le tout sur données réelles
  de l'EWC (seedées) et architecturé pour brancher du live.
- **Critère principal de réussite :** un testeur de la cible installe l'app,
  configure ses favoris et réalise un pronostic **en moins de 90 secondes**, sans
  explication orale.

---

## Engagement, fierté et expertise

- **Pourquoi ce sujet tient à cœur à l'équipe :** on est nous-mêmes la cible ;
  l'EWC à Paris est un moment unique (1ʳᵉ édition hors Arabie saoudite), on a
  envie d'y participer en construisant un truc qu'on utiliserait *vraiment* cet
  été.
- **Expertise ou spécialisation que l'équipe veut rendre visible :** ingénierie
  produit mobile temps réel — ingestion/normalisation de données externes,
  notifications, gamification, UX mobile soignée pour une cible exigeante.
- **Ce qui rendrait l'équipe fière à la fin des 168h :** que la démo donne envie
  de l'installer pour de vrai ; qu'un fan dise « ça, je le télécharge cet été ».
- **Niveau d'excellence visé, sans masquer les limites :** MVP **excellent sur un
  périmètre réduit** plutôt que médiocre sur tout — on couvre un sous-ensemble de
  jeux à fond, on assume le reste en backlog.

---

## Périmètre

### Dans le périmètre (MVP 168h)

- Onboarding + sélection de **jeux et clubs favoris** → feed/agenda personnalisé.
- **Calendrier** des tournois (filtrable par jeu, par semaine, par favoris) basé
  sur le vrai planning EWC (7 semaines, données seedées).
- **Fiche match / fiche tournoi** : équipes, horaires, format, statut, score.
- **Résultats & classements** (group stage / bracket) pour un **sous-ensemble de
  jeux** (ex. Valorant, League of Legends, CS2, Rocket League — forte présence FR).
- **Pronostics gratuits** (points virtuels, sans argent réel) + **classement**
  (global + entre amis via code d'invitation).
- **Notifications** « ton club / ton match commence bientôt ».
- **Liens utiles** : streams officiels (Twitch/YouTube), page billetterie, réseaux
  des clubs (deep links, pas de rediffusion hébergée).
- **Mode "sur place"** minimal : infos Porte de Versailles + accès transports.

### Hors périmètre (assumé, backlog post-168h)

- Billetterie / paiement / wallet de billets.
- **Paris en argent réel** (interdit : régulation ANJ jeux d'argent en France).
- Hébergement/rediffusion de flux vidéo (droits) — uniquement des liens sortants.
- Couverture **exhaustive des 24 jeux** au lancement.
- Publication store iOS + Android finalisée (on livre un build Expo / une PWA
  installable ; la publication store est hors 168h).
- Fantasy « draft cross-game » avancé, watch-party finder communautaire,
  modération de commentaires (idées validées mais reportées).

---

## Approche technique pressentie

- **Architecture ou schéma envisagé :** client mobile ↔ backend/API ↔ couche
  d'ingestion de données esport ↔ base + temps réel + push. Détail complet dans
  `volet-168h/architecture/`. Vue d'ensemble :
  - **Client** : application mobile (parcours fan, favoris, calendrier, prono).
  - **Backend-as-a-Service** : auth, base de données, temps réel, fonctions.
  - **Ingestion** : job qui récupère fixtures/résultats depuis une API esport et
    normalise en modèle interne ; **fallback panneau admin** pour les jeux non
    couverts ou pour seeder la démo.
  - **Notifications** : push sur favoris.
- **Technologies principales (stack libre, à justifier dans le dossier archi) :**
  - **React Native (Expo)** côté client → un seul code, build mobile rapide,
    push natif, parfait pour livrer en 168h. _Plan B / alternative plus légère :
    PWA Next.js installable si l'équipe préfère le web._
  - **Supabase** (Postgres + Auth + Realtime + Edge Functions) côté backend →
    on évite de coder l'auth et l'infra temps réel à la main, gain de temps massif.
  - **PandaScore API** (API de données esport couvrant Valorant, LoL, CS2,
    Dota 2, Rocket League…) comme source principale de fixtures/résultats ;
    Liquipedia + seed manuel en complément. _À valider : couverture exacte de
    l'EWC et quotas du plan gratuit._
- **Dépendances externes :** API de données esport (PandaScore), service push
  (Expo/Firebase), liens streams (Twitch/YouTube). Chaque dépendance a un plan B.
- **Données nécessaires :** calendrier officiel EWC (déjà publié, seedé), équipes/
  joueurs, résultats. **Décision clé :** la démo s'appuie sur des **données réelles
  seedées** car l'événement (6 juil.→23 août) peut ne pas avoir commencé pendant
  le sprint → le live est branché mais non bloquant pour la démo.
- **Contraintes d'accès, sécurité ou conformité :**
  - **Pronostics = points virtuels uniquement**, jamais d'argent (sinon = jeu
    d'argent régulé ANJ) — contrainte de conception non négociable.
  - **Mineurs dans la cible (16-17 ans)** : pas de données sensibles, pas d'achat,
    RGPD (consentement, minimisation, droit à l'effacement).
  - **IP/marques** : CLUTCH est un **compagnon non officiel** (projet école) ;
    usage prudent des noms/logos, liens sortants vers contenus officiels plutôt
    que réappropriation. À documenter.

---

## Organisation Git

Les logs Git servent à suivre la progression. L'équipe utilise Git comme des pros.

- **Dépôt prévu :** `https://rendu-git.etna-alternance.net/module-10344/activity-55519/group-1076680`
- **Stratégie de branches :** GitFlow allégé — `main` (stable/démo) + `develop` +
  branches `feature/xxx` mergées par Merge Request.
- **Convention de messages de commit :** Conventional Commits
  (`feat:`, `fix:`, `chore:`, `docs:`, `test:`…), en anglais ou français mais
  cohérent.
- **Rythme minimal de commit :** plusieurs commits atomiques par jour et par
  membre ; pas de commit « fourre-tout » de fin de journée.
- **Usage prévu des issues, tags ou merge requests :** issues pour le backlog,
  MR obligatoires (1 relecture mini), tags sur les jalons (`v0.1-slice`,
  `v1-demo-freeze`).
- **Responsable de la cohérence du dépôt :** _à compléter (rôle Lead / DevOps)_

---

## Équipe et responsabilités

| Membre | Rôle pressenti | Responsabilités | Risque ou dépendance |
| :--- | :--- | :--- | :--- |
| _à compléter_ | Lead / Product Owner | cap produit, périmètre, démo, coordination Git | point de blocage si absent |
| _à compléter_ | Frontend mobile | client Expo, navigation, écrans, UX | dépend des contrats d'API |
| _à compléter_ | Backend / Data | Supabase, ingestion PandaScore, modèle de données, scoring prono | dépend de l'accès API externe |
| _à compléter_ | Design / UX & GPE | identité, maquettes, affiche + pitch GPE | charge sur les deux volets |
| _à compléter_ | QA / DevOps | tests, CI, build, runbook, preuves | transverse, fin de sprint chargé |

_Adapter selon l'effectif réel ; un membre peut cumuler deux rôles._

---

## Risques principaux

| Risque | Impact | Probabilité | Réponse prévue |
| :--- | :--- | :--- | :--- |
| Pas d'API propre / complète pour les résultats EWC | Élevé | Élevée | PandaScore comme socle + panneau admin + données seedées ; isoler la source derrière une interface pour pouvoir en changer |
| Événement non commencé pendant le sprint → pas de live | Élevé | Élevée | Démo sur **données réelles seedées** ; architecture « live-ready » non bloquante pour la soutenance |
| Pronostics confondus avec des paris (régulation ANJ) | Élevé | Moyenne | **Points virtuels uniquement**, aucun argent, aucune valeur monétisable ; le documenter |
| Périmètre trop large (24 jeux) | Élevé | Élevée | MVP sur un sous-ensemble de jeux ; reste en backlog assumé |
| Droits vidéo / streaming | Moyen | Moyenne | Liens sortants vers flux officiels seulement, zéro rehosting |
| Usage des marques/logos EWC & clubs | Moyen | Moyenne | Posture « compagnon non officiel », assets sobres, liens officiels |
| Push notifications instables en 168h | Moyen | Moyenne | Fallback in-app (badge/feed) si le push n'est pas prêt à temps |
| Surcharge du membre Design (2 volets) | Moyen | Moyenne | Geler tôt l'identité visuelle, réutiliser pour GPE + app |

---

## Preuves prévues

- **tests :** unitaires sur le moteur de scoring des pronostics + tests
  d'intégration sur la couche d'ingestion (mock API) ;
- **historique Git exploitable :** commits atomiques, MR relues, tags de jalons ;
- **logs ou métriques :** logs d'ingestion, métriques de perf (temps de chargement
  calendrier, score Lighthouse si PWA), événements analytics (onboarding terminé,
  prono posé) ;
- **captures :** screenshots des écrans clés + **screencast** du parcours principal ;
- **scénario de démonstration :** détaillé dans `volet-168h/runbook-demo.md`
  (install → favoris → calendrier → fiche match → prono → classement) + **plan B**
  (build/seed local si réseau ou API HS) ;
- **documentation :** dossier architecture, README de lancement, journal de
  décisions (ADR courts) ;
- **décisions d'arbitrage :** ADR « pronos = points virtuels », « périmètre = N
  jeux », « Expo vs PWA », « source de données » ;
- **autre :** retour de 2-3 testeurs de la cible (mini test utilisateur chrono < 90s).

---

## Points à prévalider

- Le problème est-il assez clair ? → oui : suivre un événement multi-tournois
  dispersé pour un fan FR, localement.
- L'elevator pitch permet-il de comprendre cible, problème, proposition et valeur
  en < 1 min ? → à challenger en prévalidation.
- Le périmètre est-il réaliste pour 168h ? → oui si on tient le sous-ensemble de
  jeux et le seed (point à confirmer avec un coach).
- L'équipe est-elle cohérente avec le défi ? → à confirmer selon effectif réel.
- Les preuves sont-elles vérifiables ? → oui (Git, tests, screencast, testeurs).
- L'organisation Git permettra-t-elle de suivre la progression ? → oui (GitFlow
  allégé + Conventional Commits + MR + tags).
- Le sujet est-il compatible avec l'option A, B ou C choisie ? → C par défaut
  (ou A si rattaché au GPE) : **à trancher avant H0**.
- Le volet GPE est-il présent même en Option C ? → oui (affiche + pitch + assets).
- Le lien ou le découplage GPE / sprint est-il explicite ? → oui (voir « Dossiers »).

### Questions ouvertes à arbitrer avec le coach (J-6 → H0)
1. **Option A ou C ?** (dépend de votre projet GPE).
2. **Expo (mobile natif) ou PWA Next.js** comme client principal ?
3. **Quels jeux** dans le MVP ? (proposition : Valorant, LoL, CS2, Rocket League.)
4. PandaScore couvre-t-il assez l'EWC, et le **plan gratuit** suffit-il ?

---

## Retours de prévalidation

À remplir après retour coach/intervenant :

- **Décision :** prévalidé / à corriger / refusé
- **Points à corriger :**
- **Points à réduire :**
- **Points à clarifier :**
- **Date cible de nouvelle version :**

---

_Version v0.1 — fiche rédigée à J-7. Données EWC/ENC vérifiées au 01/06/2026
(EWC Paris, Paris Expo Porte de Versailles, 6 juil.→23 août 2026, 75 M$, 25
tournois ; ENC Riyadh, nov. 2026 ; les deux opérés par l'Esports World Cup
Foundation)._
