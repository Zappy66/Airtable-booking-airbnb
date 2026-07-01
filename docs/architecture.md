# 2. Architecture cible — détail complet

## 2.1 Principes directeurs

1. **Airtable = source de vérité métier**, pas un channel manager. Il stocke
   l'état interne consolidé (réservations, disponibilités, tarifs, clients,
   tâches), mais ne parle jamais directement à Airbnb ou Booking.com.
2. **n8n = orchestrateur et traducteur**, pas un entrepôt de données. Il lit
   des API externes, normalise, détecte les conflits, écrit dans Airtable, et
   éventuellement pousse des changements encadrés vers le connecteur certifié.
3. **Le connecteur certifié (Lodgify ou équivalent) reste l'unique porte
   d'entrée/sortie vers les OTA.** Ce n'est pas un choix de confort, c'est une
   contrainte structurelle : Airbnb et Booking.com n'exposent pas d'API
   ouverte à des tiers non certifiés.
4. **Toute écriture vers un OTA passe par une étape de validation explicite**
   au démarrage (Phase 3), avant d'être totalement automatisée (Phase 4).
5. **Idempotence partout** : chaque traitement doit pouvoir être rejoué sans
   dupliquer de données (clé d'idempotence = `channel_id + external_id +
   updated_at_hash`).

## 2.2 Rôle d'Airtable

- Modèle relationnel des logements, réservations, clients, ménage, tarifs.
- Interface humaine : vues filtrées (réservations du jour, ménages à faire,
  alertes ouvertes), formulaires (saisie manuelle de réservation directe,
  déclaration d'incident).
- Journal d'audit (Sync Log) et registre d'erreurs (Errors/Alerts).
- **Ce qu'Airtable ne fait pas** : gestion de la disponibilité en temps réel
  multi-canal sans risque de conflit d'écriture concurrente (limite native de
  toute base non transactionnelle distribuée) ; connectivité directe OTA ;
  facturation/paiement (hors périmètre, à governer séparément si besoin).

## 2.3 Rôle de n8n

- **Ingestion** : polling programmé (ex. toutes les 5–15 min pour les
  réservations, 1×/jour pour les tarifs) + webhooks entrants si le channel
  manager en propose (Lodgify propose des webhooks sur certains
  événements — *à vérifier dans votre plan d'abonnement*).
- **Normalisation** : transformation du format externe (Lodgify/OTA) vers le
  schéma interne Airtable (voir `docs/exemples-techniques.md`).
- **Déduplication / idempotence** : vérification systématique par clé externe
  avant tout `create`.
- **Détection de conflits** : croisement disponibilité/réservations pour
  repérer un chevauchement avant qu'il ne devienne un problème client.
- **Écriture encadrée vers l'extérieur** (Phase 3+) : mise à jour tarifs/
  restrictions vers Lodgify, avec garde-fous (fenêtre de validation, limites
  de variation de prix, alerte si écart anormal).
- **Supervision** : logs d'exécution dans Airtable (Sync Log), alertes
  Telegram/email sur échec, reprise sur erreur.

## 2.4 Rôle des connecteurs Airbnb / Booking.com

### Airbnb
- Pas d'API self-service publique pour développeurs indépendants ou
  hébergeurs individuels.
- L'accès programmatique existe uniquement via le programme **Airbnb
  Software Connectivity Partners**, réservé à des éditeurs de logiciels
  (PMS/channel managers) ayant passé une certification technique et
  contractuelle avec Airbnb. *(Étiqueté : état public connu du programme, à
  reconfirmer périodiquement — Airbnb peut faire évoluer ses conditions.)*
- Conséquence pratique : vous ne pourrez **jamais** obtenir vous-même des
  identifiants API Airbnb en tant qu'hébergeur/développeur indépendant. Le
  seul chemin est un logiciel déjà certifié (Lodgify en fait partie
  aujourd'hui).
- Alternative complémentaire : **export/import iCal** proposé nativement par
  Airbnb (dans l'extranet hôte). Lecture seule, disponibilité uniquement
  (bloqué/libre), pas de détail réservation (nom client, montant), latence de
  synchronisation de l'ordre de quelques heures selon Airbnb, pas de garantie
  de SLA.

### Booking.com
- Fonctionne via une **Connectivity API partenaire**, avec permissions
  accordées par type de connexion (contenu d'annonce, ARI — disponibilité/
  tarifs/restrictions, réservations). Accès réservé aux **Connectivity
  Providers** certifiés par Booking.com.
- Un hébergeur individuel ne peut pas demander seul un accès à cette API : il
  doit passer par un partenaire déjà certifié (channel manager/PMS).
- Alternative complémentaire : **export iCal** disponible depuis l'extranet
  Booking.com (Pulse). Mêmes limites que pour Airbnb (lecture seule,
  disponibilité seule, pas de temps réel garanti).
- Booking.com propose aussi une gestion manuelle via son extranet (Pulse) —
  utile comme filet de sécurité humain mais pas automatisable sans partenaire.

### Conséquence architecturale
Le connecteur certifié (Lodgify, ou tout remplaçant certifié Airbnb+Booking.com)
reste la **seule** brique qui parle réellement aux OTA en écriture. Airtable/
n8n s'interfacent avec **ce connecteur**, pas avec Airbnb/Booking.com
directement, sauf pour le canal iCal en lecture seule qui peut servir de
filet de sécurité redondant sur la disponibilité.

## 2.5 Flux de données détaillés

```
[Réservation créée sur Airbnb/Booking.com]
        │ (traité par Lodgify, qui a la certification)
        ▼
[Lodgify] --- API REST (poll) / Webhook (si dispo) ---> [n8n]
        │
        ▼
[n8n] -- normalise, vérifie idempotence, détecte conflit --> [Airtable: Reservations]
        │
        ├──> [Airtable: Availability] (mise à jour du calendrier interne)
        ├──> [Airtable: Cleaning Tasks] (création automatique si check-out)
        ├──> [Airtable: Sync Log] (traçabilité)
        └──> [Telegram/Email] (si conflit ou erreur détectée)
```

```
[Mise à jour tarif décidée dans Airtable (Rates)]
        │
        ▼
[n8n] -- valide règles (bornes min/max, delta %) --> [Lodgify API]
        │
        ▼
[Lodgify] --- pousse vers Airbnb/Booking.com via leur Connectivity API ---
        │
        ▼
[n8n] -- vérifie le statut de propagation (poll de confirmation) --> [Airtable: Sync Log]
```

## 2.6 Limites de la solution (à assumer explicitement)

| Limite | Impact | Mitigation |
|---|---|---|
| Latence de synchronisation (pas de temps réel garanti) | Risque de survente sur une fenêtre de quelques minutes | Polling fréquent + détection de conflit + politique de sur-réservation zéro tolérée en Phase 3/4 |
| Dépendance à l'API Lodgify (ou équivalent) | Panne/limite de quota = blocage de toute la chaîne | Cache de dernier état connu dans Airtable, alerte immédiate, mode dégradé manuel documenté |
| Pas d'accès aux messages natifs Airbnb/Booking sans partenaire | Message Log ne peut pas couvrir la messagerie OTA native si Lodgify ne l'expose pas dans son API | Vérifier le périmètre exact de l'API Lodgify ; sinon Message Log se limite aux communications sortantes propres (email/SMS) |
| Airtable n'est pas transactionnel au sens SGBD | Risque de race condition si deux workflows écrivent au même instant | Verrouillage logique via un champ "en cours de traitement" + retries avec backoff, files de traitement séquentielles dans n8n |
| RGPD | Données personnelles voyageurs stockées dans Airtable | Registre de traitement, durée de conservation définie, accès restreint par rôle Airtable |

## 2.7 Points de risque (synthèse)

1. Double réservation par désynchronisation ou par bug de mapping de dates
   (fuseaux horaires, format de date).
2. Alerte non vue à temps (dépendance à Telegram/email disponibles) →
   prévoir un second canal de secours pour les alertes critiques.
3. Changement unilatéral de l'API du channel manager (breaking change) sans
   préavis suffisant.
4. Erreur humaine en Phase 3 (validation manuelle des pushs tarifaires) si le
   volume devient trop important pour une revue manuelle sérieuse → prévoir
   des seuils au-delà desquels l'automatisation complète est activée avec
   garde-fous stricts plutôt qu'une validation humaine qui devient un
   simulacre.
5. Confusion de source de vérité pendant la période de transition (Phase 3/4)
   si certains logements sont encore gérés à la main dans Lodgify pendant que
   d'autres passent par Airtable — nécessite un champ explicite "Statut de
   migration" par logement.

## 2.8 Ce qui exige un channel manager tiers ou un partenaire certifié (récapitulatif)

- Connexion initiale à Airbnb (listing, réservations, ARI).
- Connexion initiale à Booking.com (Connectivity API, quel que soit le
  périmètre : Content, ARI ou Reservations).
- Toute automatisation d'envoi de messages via la messagerie native
  Airbnb/Booking (hors email/SMS propres).
- Certification technique/contractuelle en cas de changement de channel
  manager (délai à anticiper : plusieurs semaines à plusieurs mois selon les
  fournisseurs, **hypothèse** — à confirmer avec le fournisseur ciblé).
