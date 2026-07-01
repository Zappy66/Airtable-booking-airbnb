# 4. Blueprint n8n — 12 workflows détaillés

Convention commune à tous les workflows :
- **Nommage** : `[Domaine] – [Action]` (ex. `Reservations – Sync Lecture`).
- **Idempotence** : toute écriture Airtable est précédée d'un `Search records`
  sur la clé métier (`Channel + sys_external_id`), jamais un `Create` direct.
- **Erreurs** : chaque workflow a une branche `Error Trigger` (ou un nœud
  "Error Workflow" configuré dans les Workflow Settings n8n) qui écrit dans
  `Sync Log` (statut Échec) et `Errors/Alerts` si la sévérité le justifie, et
  envoie une alerte Telegram.
- **Credentials** : centralisés dans n8n Credentials Manager (jamais en dur
  dans les nœuds), un credential par système (Lodgify, Airtable, Telegram).

---

## Workflow 1 — Import initial des logements

- **Déclencheur** : manuel (`Manual Trigger`), exécuté une seule fois par
  environnement, puis en resynchronisation ponctuelle si de nouveaux
  logements sont ajoutés côté Lodgify.
- **Entrées** : liste des propriétés/unités via l'API Lodgify (ou export
  manuel CSV en fallback si l'API ne couvre pas ce périmètre).
- **Sorties** : enregistrements créés dans `Properties`, `Units`, `Channels`
  (pré-remplie une fois), `Listings`.
- **Logique métier** :
  1. Récupérer la liste des logements Lodgify.
  2. Pour chaque logement, vérifier s'il existe déjà une `Property`/`Unit`
     correspondante (par nom + adresse) avant de créer.
  3. Créer les `Listings` en associant chaque Unit à ses canaux actifs
     (Airbnb/Booking.com) avec leur `sys_external_id` respectif si
     disponible via l'API Lodgify.
- **Nœuds n8n** : `Manual Trigger` → `HTTP Request` (Lodgify API,
  GET properties) → `Split In Batches` → `Airtable – Search` (dédup) →
  `IF` (existe ?) → `Airtable – Create/Update` → `Set` (log) → `Airtable –
  Create` (Sync Log).
- **Pseudo-code** :
  ```
  properties = GET /lodgify/v2/properties
  for p in properties:
    existing = airtable.search("Properties", {Nom = p.name})
    if not existing:
      property_record = airtable.create("Properties", map(p))
    for unit in p.units:
      existing_unit = airtable.search("Units", {Nom = unit.name, Property = property_record.id})
      unit_record = existing_unit or airtable.create("Units", map(unit))
      for channel in unit.channels:
        airtable.upsert("Listings", key={Channel, sys_external_id}, data=map(channel))
    log("Import initial", "Success")
  ```
- **Gestion des erreurs** : si un logement Lodgify n'a pas d'équivalent clair
  (nom ambigu), il est marqué en `Errors/Alerts` sévérité `Warning` pour
  arbitrage manuel plutôt qu'une création automatique risquée.
- **Anti-doublon** : recherche par nom + adresse normalisée avant toute
  création.
- **Données écrites** : `Properties`, `Units`, `Listings`.

---

## Workflow 2 — Synchronisation des réservations (lecture)

- **Déclencheur** : `Schedule Trigger` (ex. toutes les 10 minutes) +
  `Webhook` entrant si Lodgify propose un événement `booking.created/updated`
  *(à vérifier dans votre plan d'abonnement)*.
- **Entrées** : réservations créées/modifiées depuis la dernière exécution
  (paramètre `updated_since`).
- **Sorties** : `Reservations` créées/mises à jour, `Availability` mise à
  jour en cascade, `Cleaning Tasks` déclenchées (via Workflow 5).
- **Logique métier** :
  1. Récupérer les réservations modifiées depuis le dernier `sys_last_synced_at`
     global (stocké dans un nœud `Airtable – Get` sur un enregistrement de
     configuration, ou via une variable n8n statique).
  2. Pour chacune, calculer un hash du payload normalisé.
  3. Chercher la réservation existante par `Channel + sys_external_id`.
  4. Si absente → `Create`. Si présente et hash différent → `Update`. Si hash
     identique → `Skip`.
  5. Déclencher la mise à jour `Availability` pour la plage de dates
     concernée.
- **Nœuds n8n** : `Schedule Trigger` / `Webhook` → `HTTP Request` (Lodgify,
  GET bookings updated_since=X) → `Function` (normalisation + hash) →
  `Airtable – Search` → `IF` (create/update/skip) → `Airtable – Upsert` →
  `Execute Workflow` (sous-workflow "Availability – Update") → `Airtable –
  Create` (Sync Log).
- **Pseudo-code** :
  ```
  bookings = GET /lodgify/v2/bookings?updated_since=last_sync
  for b in bookings:
    normalized = normalize(b)
    hash = sha256(json(normalized))
    existing = airtable.search("Reservations", {Channel: b.channel, sys_external_id: b.id})
    if not existing:
      airtable.create("Reservations", normalized + {sys_sync_hash: hash})
      action = "Create"
    elif existing.sys_sync_hash != hash:
      airtable.update(existing.id, normalized + {sys_sync_hash: hash})
      action = "Update"
    else:
      action = "Skip"
    trigger_workflow("Availability – Update", {reservation: normalized})
    log("Sync Réservations", action, payload=b, normalized=normalized)
  ```
- **Gestion des erreurs** : en cas d'échec HTTP, retry avec backoff
  exponentiel (3 tentatives : 30s/2min/10min) via les paramètres natifs de
  retry du nœud `HTTP Request` n8n ; si échec persistant, alerte Telegram
  `Critical` + entrée `Errors/Alerts`.
- **Anti-doublon** : clé `Channel + sys_external_id` + hash de contenu pour
  éviter les écritures inutiles.
- **Données écrites** : `Reservations`, `Availability`, `Sync Log`.

---

## Workflow 3 — Synchronisation des disponibilités

- **Déclencheur** : `Schedule Trigger` (ex. toutes les heures) + appel en
  sous-workflow depuis le Workflow 2.
- **Entrées** : calendrier de disponibilité par Unit depuis Lodgify (et,
  en complément, flux iCal Airbnb/Booking en lecture seule si souscrits
  individuellement pour redondance).
- **Sorties** : `Availability` à jour jour par jour.
- **Logique métier** :
  1. Pour chaque Unit active, récupérer le calendrier sur une fenêtre
     glissante (ex. J à J+365).
  2. Comparer à l'état actuel dans `Availability`.
  3. Mettre à jour uniquement les jours dont le statut a changé.
  4. Si une source iCal externe indique un blocage non présent dans Lodgify
     (ex. blocage direct saisi sur l'extranet Airbnb), créer un blocage
     `Bloqué iCal externe` — sans écraser un statut `Réservé` existant.
- **Nœuds n8n** : `Schedule Trigger` → `HTTP Request` (Lodgify calendar) →
  `HTTP Request` (iCal parse, via nœud `ICS`/`Read Binary File` + `Function`
  de parsing) → `Merge` (fusion des deux sources, priorité à Lodgify) →
  `Function` (diff avec état Airtable) → `Airtable – Update (batch)`.
- **Pseudo-code** :
  ```
  calendar_lodgify = GET /lodgify/v2/availability?unit=U&from=today&to=today+365
  calendar_ical = parse_ical(fetch(unit.ical_url_airbnb))
  merged = merge(calendar_lodgify, calendar_ical, priority="lodgify")
  current = airtable.list("Availability", {Unit: U})
  diffs = compute_diff(current, merged)
  for d in diffs:
    airtable.upsert("Availability", key={Unit, Date}, data=d)
  log("Sync Disponibilité", "Update", count=len(diffs))
  ```
- **Gestion des erreurs** : si le flux iCal est inaccessible (timeout,
  format invalide), ne pas bloquer la synchro Lodgify — logguer un
  `Warning`, continuer avec la seule source fiable.
- **Anti-doublon** : upsert par clé `Unit + Date`, jamais d'insertion pure.
- **Données écrites** : `Availability`, `Sync Log`.

---

## Workflow 4 — Synchronisation des tarifs

- **Déclencheur** : `Schedule Trigger` quotidien (lecture) ; déclenchement
  manuel ou par changement dans Airtable (`Airtable Trigger` sur la table
  `Rates`, champ `Statut de propagation = À pousser`) pour l'écriture
  (Phase 3+ uniquement).
- **Entrées (lecture)** : tarifs actuels par Unit/date depuis Lodgify.
- **Sorties (lecture)** : `Rates` à jour.
- **Entrées (écriture, Phase 3+)** : lignes `Rates` marquées `À pousser`.
- **Sorties (écriture)** : mise à jour du tarif dans Lodgify (qui répercute
  vers Airbnb/Booking.com via sa propre certification), puis statut
  `Poussé` ou `Erreur` dans Airtable.
- **Logique métier (écriture)** :
  1. Lire les lignes `Rates` à pousser.
  2. Valider des garde-fous : delta de prix < X % par rapport à la veille,
     prix > 0, dans les bornes min/max définies par Unit.
  3. Si validation échoue → statut `Erreur` + alerte, **aucun push**.
  4. Si validation OK → push vers l'API Lodgify → vérifier la réponse →
     statut `Poussé` ou `Erreur`.
- **Nœuds n8n** : `Airtable Trigger` (nouvelles lignes "À pousser") →
  `Function` (validation garde-fous) → `IF` → `HTTP Request` (Lodgify PUT
  rates) → `Airtable – Update` (statut) → `Airtable – Create` (Sync Log).
- **Pseudo-code** :
  ```
  rows = airtable.list("Rates", {Statut: "À pousser"})
  for r in rows:
    if not within_bounds(r) or abs(delta_pct(r)) > MAX_DELTA:
      airtable.update(r.id, {Statut: "Erreur"})
      alert("Rate hors bornes", r)
      continue
    resp = PUT /lodgify/v2/rates {unit: r.unit, date: r.date, price: r.price}
    if resp.ok:
      airtable.update(r.id, {Statut: "Poussé", sys_last_synced_at: now()})
    else:
      airtable.update(r.id, {Statut: "Erreur"})
      alert("Échec push tarif", r)
  ```
- **Gestion des erreurs** : aucune tentative de "corriger" automatiquement un
  tarif hors bornes — toujours escalade humaine via `Errors/Alerts`.
- **Anti-doublon** : traitement par `Airtable Trigger` sur changement de
  statut uniquement (pas de re-traitement des lignes déjà `Poussé`).
- **Données écrites** : `Rates`, `Sync Log`, `Errors/Alerts` (si échec).

---

## Workflow 5 — Création de tâches ménage

- **Déclencheur** : `Airtable Trigger` sur `Reservations` (changement vers
  statut `Confirmée` ou date de départ approchant).
- **Entrées** : réservation confirmée avec date de départ.
- **Sorties** : ligne `Cleaning Tasks` créée, liée à la réservation et à
  l'unité.
- **Logique métier** :
  1. Vérifier qu'aucune tâche ménage n'existe déjà pour cette réservation
     (anti-doublon).
  2. Créer la tâche à la date de départ, type `Ménage standard`, statut
     `À faire`.
  3. Si la réservation suivante sur la même Unit arrive moins de 24h après
     ce départ, marquer la tâche en priorité `Urgente` (champ additionnel
     optionnel) et déclencher une alerte dédiée.
- **Nœuds n8n** : `Airtable Trigger` → `Airtable – Search` (Cleaning Tasks
  existantes) → `IF` → `Airtable – Search` (réservation suivante sur la même
  Unit) → `Function` (calcul urgence) → `Airtable – Create`.
- **Pseudo-code** :
  ```
  on reservation.status == "Confirmée":
    existing_task = airtable.search("Cleaning Tasks", {Reservation: reservation.id})
    if existing_task: return  # déjà créée
    next_res = airtable.search_next_checkin(unit=reservation.unit, after=reservation.checkout)
    urgent = next_res and (next_res.checkin - reservation.checkout) < 24h
    airtable.create("Cleaning Tasks", {
      Unit: reservation.unit, Reservation: reservation.id,
      Date: reservation.checkout, Statut: "À faire",
      Type: "Ménage standard", Créée_automatiquement: true
    })
    if urgent: alert("Ménage urgent", reservation)
  ```
- **Gestion des erreurs** : si la réservation n'a pas d'Unit résolue (erreur
  de mapping en amont), ne pas créer de tâche — logguer `Errors/Alerts`.
- **Anti-doublon** : recherche systématique par `Reservation` liée avant
  création.
- **Données écrites** : `Cleaning Tasks`.

---

## Workflow 6 — Gestion des annulations

- **Déclencheur** : détecté au sein du Workflow 2 (statut passé à `Annulée`)
  ou `Webhook` dédié si Lodgify l'expose.
- **Entrées** : réservation dont le statut devient `Annulée`.
- **Sorties** : `Availability` libérée, `Cleaning Tasks` annulées si non
  débutées, alerte si annulation tardive (< 48h avant arrivée).
- **Logique métier** :
  1. Mettre à jour le statut de la réservation à `Annulée` + date
     d'annulation.
  2. Repasser les jours `Availability` concernés à `Disponible` (sauf si
     un blocage manuel indépendant existe).
  3. Annuler (statut `Bloquée` ou suppression logique) la tâche ménage
     associée si elle n'a pas encore démarré.
  4. Si l'annulation intervient à moins de 48h de l'arrivée → alerte
     `Warning` (impact opérationnel potentiel : ménage déjà planifié,
     fournisseur prévenu).
- **Nœuds n8n** : (suite du Workflow 2) `IF` (statut = Annulée) → `Airtable –
  Update` (Availability batch) → `Airtable – Search/Update` (Cleaning Tasks)
  → `IF` (délai < 48h) → `Telegram – Send Message`.
- **Pseudo-code** :
  ```
  if reservation.status == "Annulée":
    airtable.update_range("Availability", unit, checkin, checkout, {Statut: "Disponible"})
    task = airtable.search("Cleaning Tasks", {Reservation: reservation.id, Statut: "À faire"})
    if task: airtable.update(task.id, {Statut: "Bloquée", Notes: "Annulée"})
    if (reservation.checkin - now()) < 48h:
      alert_telegram("Annulation tardive", reservation)
  ```
- **Gestion des erreurs** : si la libération de disponibilité entre en
  conflit avec un autre blocage (ex. maintenance planifiée), ne pas écraser
  — créer une entrée `Errors/Alerts` pour arbitrage.
- **Anti-doublon** : idempotent par nature (mise à jour d'un statut déjà
  connu, rejouable sans effet de bord).
- **Données écrites** : `Reservations`, `Availability`, `Cleaning Tasks`.

---

## Workflow 7 — Remontée des erreurs

- **Déclencheur** : `Error Trigger` global, rattaché à tous les workflows
  critiques via les paramètres "Error Workflow" de n8n (Settings → chaque
  workflow pointe vers celui-ci en cas d'échec non catché).
- **Entrées** : objet d'erreur n8n (`workflow`, `node`, `error message`,
  `execution ID`).
- **Sorties** : ligne `Errors/Alerts` + `Sync Log` (statut Échec) + message
  Telegram/email selon sévérité.
- **Logique métier** :
  1. Classifier la sévérité (heuristique simple : erreur d'authentification
     ou timeout répété = `Critical` ; donnée invalide isolée = `Warning`).
  2. Écrire dans `Errors/Alerts`.
  3. Notifier le canal approprié.
- **Nœuds n8n** : `Error Trigger` → `Function` (classification) → `Airtable
  – Create` (Errors/Alerts) → `IF` (sévérité) → `Telegram – Send Message` /
  `Send Email`.
- **Pseudo-code** :
  ```
  on error(e):
    severity = classify(e)
    airtable.create("Errors/Alerts", {
      Sévérité: severity, Type: map_error_type(e),
      Source: e.workflow.name, Description: e.message,
      Statut: "Nouveau"
    })
    if severity in ["Critical", "Warning"]:
      notify(severity, e)
  ```
- **Gestion des erreurs** : ce workflow est le filet de sécurité final — s'il
  échoue lui-même, prévoir une alerte de "heartbeat" séparée (Workflow 9)
  qui détecterait son silence.
- **Anti-doublon** : non applicable (chaque erreur est un événement,
  regroupement visuel possible via une vue Airtable groupée par `Type
  d'erreur` + `Source`).
- **Données écrites** : `Errors/Alerts`, `Sync Log`.

---

## Workflow 8 — Détection de conflits de réservation

- **Déclencheur** : `Schedule Trigger` (ex. toutes les 15 minutes) ou en
  sous-workflow après chaque création/mise à jour de réservation (Workflow
  2).
- **Entrées** : ensemble des réservations `Confirmée` par Unit.
- **Sorties** : entrée `Errors/Alerts` sévérité `Critical` en cas de
  chevauchement de dates sur une même Unit.
- **Logique métier** :
  1. Pour chaque Unit, lister les réservations confirmées triées par date
     d'arrivée.
  2. Détecter tout chevauchement (`checkin_B < checkout_A` alors que
     `checkin_A < checkin_B`).
  3. Si conflit détecté et pas déjà signalé (vérifier `Errors/Alerts`
     existante non résolue pour ce couple), créer l'alerte et marquer les
     deux réservations `Conflit détecté = true`.
- **Nœuds n8n** : `Schedule Trigger` → `Airtable – List` (Reservations
  confirmées) → `Function` (algorithme de détection de chevauchement,
  groupé par Unit) → `IF` (conflit + non déjà signalé) → `Airtable – Update`
  (flag) → `Airtable – Create` (Errors/Alerts) → `Telegram – Send Message`.
- **Pseudo-code** :
  ```
  by_unit = group_by(reservations, "Unit")
  for unit, resas in by_unit.items():
    sorted_resas = sort_by(resas, "checkin")
    for i in range(len(sorted_resas) - 1):
      a, b = sorted_resas[i], sorted_resas[i+1]
      if b.checkin < a.checkout:
        if not already_flagged(a, b):
          airtable.update([a.id, b.id], {Conflit_détecté: true})
          airtable.create("Errors/Alerts", {
            Sévérité: "Critical", Type: "Conflit de réservation",
            Description: f"Chevauchement {a.ref} / {b.ref} sur {unit.name}"
          })
          alert_telegram_urgent(a, b, unit)
  ```
- **Gestion des erreurs** : ce workflow est volontairement en lecture seule
  sur `Reservations` (hors flag) — **aucune annulation automatique**, la
  décision de laquelle des deux réservations honorer reste humaine.
- **Anti-doublon** : vérification qu'une alerte non résolue n'existe pas déjà
  pour la même paire de réservations avant d'en recréer une.
- **Données écrites** : `Reservations` (flag), `Errors/Alerts`.

---

## Workflow 9 — Logs d'exécution (et purge)

- **Déclencheur** : appelé en sous-workflow (`Execute Workflow`) depuis
  chaque workflow ci-dessus ; + `Schedule Trigger` hebdomadaire pour la
  purge.
- **Entrées** : détails d'exécution (workflow, action, payload, durée,
  statut).
- **Sorties** : ligne `Sync Log` ; suppression/archivage des logs > 90 jours.
- **Logique métier** :
  1. Écriture systématique d'une ligne de log à chaque appel.
  2. Une fois par semaine : exporter (CSV vers stockage externe, ex. via
     nœud `Google Drive`/`S3` si disponible) puis supprimer les lignes
     `Sync Log` de plus de 90 jours pour maîtriser le volume de la base
     Airtable.
- **Nœuds n8n** : (log) `Airtable – Create`. (purge) `Schedule Trigger` →
  `Airtable – List` (filtre date < now-90j) → `Function` (export CSV) →
  `Airtable – Delete (batch)`.
- **Gestion des erreurs** : la purge ne doit jamais supprimer une ligne liée
  à une alerte `Errors/Alerts` encore `Nouveau`/`En cours` — filtrer en
  conséquence.
- **Anti-doublon** : non applicable.
- **Données écrites** : `Sync Log`.

---

## Workflow 10 — Alertes Telegram / Email

- **Déclencheur** : appelé en sous-workflow par tous les workflows
  générant une alerte (7, 8, 6, 4).
- **Entrées** : sévérité, message, entité liée.
- **Sorties** : message envoyé sur Telegram (canal technique dédié) et/ou
  email selon sévérité et heure (ex. `Critical` → Telegram immédiat + email
  ; `Warning` → Telegram seul ; `Info` → digest quotidien groupé).
- **Logique métier** :
  1. Router selon la sévérité.
  2. Formatter un message lisible (émoji de sévérité, lien vers
     l'enregistrement Airtable concerné via URL directe
     `https://airtable.com/{base}/{table}/{record}`).
  3. Marquer `Notification envoyée = true` sur l'entrée `Errors/Alerts`.
- **Nœuds n8n** : `Execute Workflow Trigger` → `Switch` (sévérité) →
  `Telegram – Send Message` / `Send Email` → `Airtable – Update` (flag
  notifié).
- **Gestion des erreurs** : si l'envoi Telegram échoue (token invalide,
  réseau), fallback automatique vers email pour les alertes `Critical`
  uniquement.
- **Anti-doublon** : ne renotifie pas une alerte déjà `Notification envoyée
  = true` sauf changement de sévérité.
- **Données écrites** : `Errors/Alerts` (flag notifié).

---

## Workflow 11 — Reprise sur erreur

- **Déclencheur** : `Schedule Trigger` (ex. toutes les 30 minutes), en
  complément des retries natifs par nœud.
- **Entrées** : lignes `Sync Log` en statut `Échec` des dernières 24h dont le
  type d'erreur est classé "rejouable" (timeout, erreur réseau — pas les
  erreurs de validation métier).
- **Sorties** : nouvelle tentative du traitement d'origine.
- **Logique métier** :
  1. Lister les échecs rejouables non encore retentés plus de N fois
     (champ additionnel `Tentatives` à ajouter sur `Sync Log` si ce
     workflow est activé).
  2. Rejouer le payload d'origine via le sous-workflow concerné.
  3. Si succès → mise à jour du log. Si échec après N tentatives → escalade
     `Critical` définitive (pas de boucle infinie).
- **Nœuds n8n** : `Schedule Trigger` → `Airtable – List` (Sync Log filtré) →
  `IF` (tentatives < max) → `Execute Workflow` (rejeu) → `Airtable – Update`.
- **Pseudo-code** :
  ```
  failed = airtable.list("Sync Log", {Statut: "Échec", Rejouable: true, Tentatives_lt: MAX})
  for f in failed:
    result = execute_workflow(f.workflow, f.payload_brut)
    airtable.update(f.id, {
      Statut: "Succès" if result.ok else "Échec",
      Tentatives: f.tentatives + 1
    })
    if not result.ok and f.tentatives + 1 >= MAX:
      alert_critical("Échec définitif après reprise", f)
  ```
- **Gestion des erreurs** : plafond strict de tentatives pour éviter les
  boucles ; toute erreur de validation métier (ex. tarif hors bornes) n'est
  **jamais** rejouée automatiquement.
- **Anti-doublon** : le rejeu utilise le même `sys_idempotency_key` — donc
  sans risque de double création même si le premier essai avait
  partiellement réussi.
- **Données écrites** : `Sync Log` (mise à jour), `Errors/Alerts` (si échec
  définitif).

---

## Workflow 12 — Idempotence transverse (principe, pas un workflow isolé)

Ce n'est pas un workflow au sens strict mais une **pratique appliquée dans
tous les workflows ci-dessus**, formalisée ici pour être explicite :

- Chaque enregistrement synchronisé porte une clé d'idempotence :
  `sys_idempotency_key = sha256(channel_id + "_" + external_id)`.
- Avant toute écriture, un nœud `Airtable – Search` vérifie l'existence de
  cette clé.
- Le contenu est comparé via `sys_sync_hash` (hash du payload normalisé) pour
  éviter les écritures "no-op" qui polluent `sys_updated_at` et les logs.
- Toute opération n8n rejouable (retry natif, Workflow 11) réutilise
  exactement le même payload et la même clé — un rejeu ne peut donc jamais
  créer de doublon, seulement confirmer ou corriger un état existant.
- Les opérations de suppression ne sont **jamais** automatiques sur
  `Reservations` : on utilise uniquement des changements de statut
  (`Annulée`), jamais de `Delete` réel, pour préserver un historique complet
  et permettre un audit/rollback.
