# Migration Lodgify → Airtable + n8n — Dossier technique

Dossier d'architecture pour remplacer **progressivement** Lodgify par une stack
personnalisée : **Airtable** comme base métier centrale et **n8n** (VPS) comme
orchestrateur, tout en gardant une connectivité **réaliste** avec Airbnb et
Booking.com.

> **Message le plus important de tout ce dossier** : Airtable + n8n ne peuvent
> **pas** se substituer nativement à un channel manager certifié pour la
> connectivité OTA (Airbnb / Booking.com). Ils peuvent en revanche devenir le
> **cerveau métier et opérationnel** (source de vérité, automatisations,
> ménage, alertes, reporting) au-dessus d'un connecteur certifié — que ce
> connecteur reste Lodgify ou soit remplacé par un channel manager tiers plus
> ouvert en API. Toute promesse de "connexion directe Airtable ↔ Booking.com"
> ou "Airtable ↔ Airbnb" en écriture serait mensongère : ce dossier ne fait pas
> cette promesse.

## Sommaire du dossier

| Fichier | Contenu |
|---|---|
| `README.md` (ce fichier) | Résumé exécutif, architecture cible, plan de migration condensé, roadmap, étapes immédiates |
| [`docs/architecture.md`](docs/architecture.md) | Architecture détaillée : rôles, flux, limites, risques, ce qui exige un partenaire certifié |
| [`docs/airtable-blueprint.md`](docs/airtable-blueprint.md) | Schéma Airtable complet : 12 tables, champs, types, clés, relations, vues |
| [`docs/n8n-blueprint.md`](docs/n8n-blueprint.md) | 12 workflows n8n détaillés : déclencheurs, logique, nœuds, pseudo-code, anti-doublon |
| [`docs/migration-plan.md`](docs/migration-plan.md) | Plan de migration en 6 phases (0 à 5), avec critères de validation et rollback |
| [`docs/checklist-operationnelle.md`](docs/checklist-operationnelle.md) | Checklist d'implémentation manuelle + mode opératoire étape par étape |
| [`docs/risques-garde-fous.md`](docs/risques-garde-fous.md) | Risques, garde-fous, ce qui est réellement possible vs non |
| [`docs/exemples-techniques.md`](docs/exemples-techniques.md) | JSON Airtable, mappings OTA→Airtable, payloads n8n, normalisation |

---

## 1. Résumé exécutif

Vous exploitez actuellement Lodgify comme channel manager (connectivité
Airbnb/Booking.com) et PMS. L'objectif est de reprendre la main sur la donnée
et l'opérationnel (Airtable + n8n) sans perdre la connectivité OTA qui, elle,
reste **juridiquement et techniquement contrôlée par des partenariats
certifiés** (Airbnb Software Connectivity Partners, Booking.com Connectivity
Partners).

**Ce qui est réaliste et vaut la peine d'être construit maintenant :**
- Airtable comme **source de vérité métier unique** (logements, réservations,
  clients, ménage, tarifs, historique), avec un schéma robuste et évolutif.
- n8n comme **orchestrateur** : import, synchronisation, détection de
  conflits, création de tâches ménage, alerting, logs, idempotence.
- Une intégration **API vers Lodgify** (ou tout autre channel manager
  certifié conservé/choisi) comme **unique porte d'entrée/sortie vers les
  OTA**, avec Airtable qui consomme (et dans certains cas pousse) cette API.
- Un canal **iCal en lecture seule** en complément/fallback pour la
  disponibilité uniquement (pas de tarifs, pas de détails réservation, pas de
  garantie temps réel).

**Ce qui n'est pas réaliste sans partenariat certifié :**
- Une connexion API directe "maison" Airtable/n8n ↔ Airbnb pour créer, modifier
  ou annuler des réservations, ou pousser des tarifs/disponibilités. Airbnb ne
  distribue pas d'accès API en self-service à des développeurs indépendants ;
  l'accès "Airbnb API" est réservé à des partenaires certifiés
  (Software Connectivity Partners), avec un processus de certification propre
  à des éditeurs de PMS/channel managers, pas à un hébergeur individuel.
  *(Hypothèse étiquetée : ceci reflète l'état public connu du programme
  partenaire Airbnb ; à revérifier auprès d'Airbnb si la situation évolue.)*
- Une connexion API directe Airtable/n8n ↔ Booking.com pour la même raison :
  Booking.com opère via une **Connectivity API partenaire**, réservée à des
  fournisseurs de connectivité certifiés (channel managers, PMS), avec des
  permissions accordées par type de connexion (Content API, ARI, Reservations
  API). Un particulier ou une petite structure ne peut pas obtenir seul les
  identifiants de cette API sans passer par la certification ou par un
  partenaire déjà certifié.
- Toute solution de scraping/automatisation navigateur pour contourner ces
  limitations viole les CGU des deux plateformes, expose le compte à la
  suspension, et **n'est pas recommandée** dans ce dossier.

**Conclusion d'architecture :** on garde (au moins) un connecteur certifié
(Lodgify, ou un channel manager alternatif si vous décidez de changer) comme
**passerelle OTA**, et on construit Airtable + n8n **par-dessus**, connecté à
ce connecteur via son API documentée. C'est la seule approche "non fausse
solution" compatible avec vos contraintes.

---

## 2. Architecture cible (condensé — détail dans `docs/architecture.md`)

```
                    ┌───────────────────────────┐
                    │   Airbnb / Booking.com     │
                    │  (via partenaire certifié) │
                    └─────────────┬─────────────┘
                                  │ API partenaire certifiée
                                  │ (Lodgify ou autre channel manager)
                                  ▼
                    ┌───────────────────────────┐
                    │  Channel Manager certifié │  ← reste le SEUL point
                    │  (Lodgify / alternative)  │    de contact direct OTA
                    └─────────────┬─────────────┘
                                  │ API REST documentée + Webhooks
                                  ▼
                    ┌───────────────────────────┐
                    │        n8n (VPS)          │  ← orchestrateur
                    │  workflows idempotents,   │
                    │  logs, retries, alerting  │
                    └─────────────┬─────────────┘
                                  │ Airtable API
                                  ▼
                    ┌───────────────────────────┐
                    │         Airtable          │  ← source de vérité
                    │  Properties / Units /      │    métier + opérationnelle
                    │  Reservations / Guests /   │
                    │  Availability / Rates /    │
                    │  Cleaning / Logs / Alerts  │
                    └─────────────┬─────────────┘
                                  │
                     ┌────────────┼─────────────┐
                     ▼            ▼              ▼
              Équipe ménage  Interfaces      Telegram/Email
              (vues/formulaires) direction    (alertes)
```

- **Airtable** : base métier + interface opérationnelle (vues filtrées,
  formulaires, tableaux de bord). Aucune logique de connectivité OTA native.
- **n8n** : toute la logique d'intégration, de normalisation, d'idempotence,
  de retry et d'alerting. Aucune donnée n'est "source de vérité" dans n8n —
  il orchestre, il ne stocke pas (sauf logs d'exécution transitoires).
- **Channel manager certifié** : reste responsable de la relation contractuelle
  et technique avec Airbnb/Booking.com (ARI, réservations, paiements le cas
  échéant, contenu d'annonce).
- **Limites assumées** : latence de synchronisation (minutes, pas
  millisecondes), pas de double-écriture non contrôlée, pas de suppression
  automatique de réservation sans validation humaine sur les cas ambigus.

### Points de risque majeurs
1. **Doubles réservations** si deux canaux écrivent le calendrier sans verrou
   d'idempotence ni détection de conflit (traité par le workflow
   "Détection de conflits", `docs/n8n-blueprint.md`).
2. **Dépendance à l'API du channel manager** : si Lodgify change son API ou
   ses quotas, toute la chaîne est impactée → prévoir une couche
   d'abstraction (normalisation) dans n8n pour limiter le couplage.
3. **Décalage de statut** entre annulation OTA et mise à jour Airtable si le
   webhook échoue → nécessite un job de réconciliation périodique (polling de
   sécurité), pas uniquement du webhook.
4. **Données personnelles voyageurs (RGPD)** : Airtable devient un entrepôt de
   données personnelles → prévoir base légale, durée de conservation, accès
   restreint.

### Ce qui exige un channel manager / partenaire certifié
- Toute création/modification/annulation de réservation *poussée* vers
  Airbnb ou Booking.com.
- Toute mise à jour de tarifs ou de restrictions de séjour poussée vers ces
  OTA.
- Tout accès aux messages intégrés de la plateforme (inbox Airbnb/Booking).
- La certification elle-même (délais, exigences techniques, volumétrie) — à
  ne pas sous-estimer si vous envisagez de remplacer Lodgify par un connecteur
  moins cher : vérifiez que l'alternative est **déjà certifiée** Airbnb ET
  Booking.com avant de vous engager (ex. catégories de solutions : Hostaway,
  Smoobu, Guesty, Beds24, Rentals United — **à valider vous-même au cas par
  cas, ceci n'est pas une recommandation commerciale ferme mais une piste de
  recherche**).

---

## 3–4. Schéma Airtable & Workflows n8n

Le détail complet (12 tables avec champs/types/clés/relations/vues, et 12
workflows avec déclencheurs/pseudo-code/gestion d'erreur) est dans :
- [`docs/airtable-blueprint.md`](docs/airtable-blueprint.md)
- [`docs/n8n-blueprint.md`](docs/n8n-blueprint.md)

---

## 5. Plan de migration (condensé — détail dans `docs/migration-plan.md`)

| Phase | Objectif | Durée indicative | Risque |
|---|---|---|---|
| 0. Audit | Cartographier l'existant Lodgify, volumétrie, contrats OTA | 1–2 sem. | Faible |
| 1. Airtable back-office seul | Airtable = miroir en lecture de Lodgify, aucune écriture OTA | 2–4 sem. | Faible |
| 2. Lecture seule OTA | n8n lit Lodgify (réservations, dispo, tarifs) → Airtable | 3–6 sem. | Faible/Moyen |
| 3. Synchronisations partielles | Écriture encadrée (ménage, statuts internes) ; tarifs/dispo *proposés* mais validés avant push | 4–8 sem. | Moyen |
| 4. Bascule opérationnelle encadrée | Airtable pilote le quotidien, Lodgify reste le connecteur OTA de fait | continu | Moyen/Élevé |
| 5. Retrait de Lodgify | Uniquement si un remplaçant certifié est validé en double-run stable | N/A tant que non validé | Élevé si précipité |

**Règle non négociable** : on ne retire jamais Lodgify (ou tout connecteur
certifié) tant qu'aucun remplaçant certifié équivalent n'est en place et
validé en double-run sur au moins un cycle de réservation complet.

---

## 8. Roadmap MVP → Production (condensé — détail dans les fichiers dédiés)

**MVP (Phases 0→2, ~6-10 semaines) :**
- Airtable : tables Properties, Units, Reservations, Guests, Availability,
  Sync Log, Errors/Alerts (le strict nécessaire).
- n8n : import initial, synchro réservations (lecture seule Lodgify →
  Airtable), création tâches ménage, alertes Telegram basiques, logs.
- Aucune écriture vers Lodgify ni vers les OTA. Objectif : fiabiliser la
  lecture avant toute écriture.

**Cible long terme (Phases 3→5) :**
- 12 tables complètes, Rates + Channels + Listings pleinement modélisés.
- Workflows bidirectionnels encadrés (tarifs/dispo poussés avec validation),
  détection de conflits automatisée, reprise sur erreur, idempotence stricte
  partout, dashboard de supervision.
- Décision argumentée (garder Lodgify vs migrer vers un autre channel
  manager certifié) prise **après** retour d'expérience du MVP, pas avant.

---

## Étapes à faire par moi maintenant

1. **Auditer l'accès API Lodgify actuel** : dans votre compte Lodgify,
   vérifier le plan d'abonnement souscrit et si l'accès API v2 + webhooks est
   inclus (souvent réservé aux plans supérieurs). Récupérer une clé API de
   test.
2. **Lister vos logements réels** (nom, adresse, capacité, IDs Airbnb/Booking
   si visibles dans Lodgify) pour préparer l'import initial Airtable.
3. **Créer une base Airtable dédiée** (workspace séparé du reste) et me
   donner (ou vous donner) accès pour générer le schéma des 12 tables
   (`docs/airtable-blueprint.md`).
4. **Provisionner/valider votre instance n8n VPS** : version à jour, HTTPS,
   webhook public accessible, credentials manager activé.
5. **Créer un bot Telegram** (via @BotFather) dédié aux alertes techniques
   (conflits, échecs de synchro) — étape rapide, à faire tôt car réutilisée
   dans presque tous les workflows.
6. **Ne rien couper côté Lodgify/Airbnb/Booking.com pour l'instant** : la
   Phase 1 est un miroir en lecture seule, zéro risque opérationnel.
7. **Décider si vous voulez évaluer un channel manager alternatif** (pour la
   phase 5) — uniquement une réflexion à ce stade, pas une action technique
   immédiate.

## Ce que tu peux préparer automatiquement pour moi ensuite

- Structure CSV d'import pour chaque table Airtable (Properties, Units,
  Guests…) prête à importer manuellement ou via l'API Airtable.
- JSON exportable des workflows n8n (au moins les 3 workflows du MVP :
  import initial, synchro réservations, création tâches ménage) prêts à
  importer dans votre instance n8n.
- Script/documentation de création automatisée de la base Airtable via l'API
  Airtable MCP (tables + champs + vues), si vous me donnez le feu vert pour
  créer la base directement.
- Modèle de mapping normalisé (table de correspondance statuts
  Lodgify/Airbnb/Booking.com → statuts internes Airtable).
- Plan de tests détaillé (scénarios de double réservation, annulation
  tardive, panne webhook, reprise après erreur) pour valider chaque phase
  avant bascule.

Dites-moi lequel de ces artefacts vous voulez en premier — je recommande de
commencer par le **CSV d'import Airtable** et le **workflow n8n "synchro
réservations en lecture seule"**, qui sont les deux blocs qui débloquent la
Phase 1/2 immédiatement.
