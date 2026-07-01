# 3-4. Blueprint Airtable — schéma de données complet

## Conventions de nommage

- **Tables** : nom anglais, PascalCase, pluriel (`Properties`, `Reservations`,
  `Cleaning Tasks`) — cohérent avec les intégrations n8n/API qui référencent
  les noms de table.
- **Champs métier** (lus par les humains) : libellé clair en français, Title
  Case (`Statut réservation`, `Date d'arrivée`).
- **Champs techniques/système** : préfixe `sys_` en anglais snake_case
  (`sys_external_id`, `sys_sync_hash`, `sys_last_synced_at`,
  `sys_created_at`, `sys_source`). Toujours en fin de table, regroupés dans
  une vue "Technique" dédiée pour ne pas polluer l'usage quotidien.
- **Identifiants externes par plateforme** : jamais de colonne dédiée par OTA
  (`airbnb_id`, `booking_id`...). À la place, un champ générique
  `sys_external_id` + une liaison vers la table `Channels` qui précise la
  plateforme. Ceci permet d'ajouter un nouveau canal (VRBO, direct booking,
  etc.) sans modifier le schéma.
- **Statuts** : toujours un champ `Single select` avec une liste fermée et
  documentée dans la description du champ Airtable, jamais du texte libre.
- **Clé métier** : quand une entité peut être créée manuellement ET par
  synchro (ex. Reservations), la clé d'unicité fonctionnelle est
  `Channel + sys_external_id` (avec contrainte applicative côté n8n, Airtable
  ne supportant pas nativement les contraintes d'unicité composées — à
  vérifier via une automation Airtable "Find records" avant insertion).

## Vue d'ensemble des relations

```
Properties 1---N Units 1---N Listings N---1 Channels
                    │                          │
                    │ 1                        │ 1
                    N                          N
              Availability              (via Listings)
                    │
              Reservations N---1 Guests
                    │  1
                    N
            Cleaning Tasks
                    
Reservations 1---N Message Log
Rates N---1 Units
Sync Log / Errors-Alerts : tables transverses, référencées par texte (nom table + record ID) car Airtable ne permet pas de lien polymorphe natif
```

---

## Table 1 — `Properties`

**Objectif** : représenter le bien immobilier physique (adresse, structure
juridique/propriétaire), niveau le plus haut de la hiérarchie.

| Champ | Type Airtable | Obligatoire | Exemple |
|---|---|---|---|
| Nom propriété *(clé métier)* | Texte (Single line) | Oui | "Villa Les Oliviers" |
| Adresse | Texte (Long text) | Oui | "12 rue des Lilas, 06000 Nice" |
| Ville | Single line text | Oui | "Nice" |
| Pays | Single select | Oui | "France" |
| Code postal | Single line text | Non | "06000" |
| Devise par défaut | Single select | Oui | "EUR" |
| Fuseau horaire | Single select | Oui | "Europe/Paris" |
| Statut | Single select (`Actif`/`Inactif`/`En travaux`) | Oui | "Actif" |
| Units (liaison) | Link to `Units` | Auto | — |
| Notes | Long text | Non | — |
| sys_created_at | Created time | Auto | — |
| sys_updated_at | Last modified time | Auto | — |

**Vues utiles** : `Actives`, `Par pays`, `En travaux (à surveiller)`.

---

## Table 2 — `Units`

**Objectif** : le logement réellement commercialisable (une Property peut
contenir plusieurs Units — immeuble multi-appartements — ou une seule).

| Champ | Type | Obligatoire | Exemple |
|---|---|---|---|
| Nom unité *(clé métier)* | Single line text | Oui | "Appartement 2B" |
| Property | Link to `Properties` | Oui | Villa Les Oliviers |
| Capacité max | Number (integer) | Oui | 4 |
| Nb chambres | Number | Oui | 2 |
| Nb salles de bain | Number | Oui | 1 |
| Statut | Single select (`Actif`/`Maintenance`/`Archivé`) | Oui | "Actif" |
| Équipements | Multiple select | Non | "Wifi", "Parking", "Clim" |
| Photo principale | Attachment | Non | — |
| Listings (liaison) | Link to `Listings` | Auto | — |
| Availability (liaison) | Link to `Availability` | Auto | — |
| Rates (liaison) | Link to `Rates` | Auto | — |
| sys_created_at / sys_updated_at | Created/Modified time | Auto | — |

**Vues utiles** : `Actives par propriété`, `En maintenance`.

---

## Table 3 — `Channels`

**Objectif** : référentiel des canaux de distribution (OTA, direct, autre),
avec le **niveau réel de connectivité** — pièce centrale pour ne jamais
sur-promettre une intégration qui n'existe pas.

| Champ | Type | Obligatoire | Exemple |
|---|---|---|---|
| Nom canal *(clé métier)* | Single line text | Oui | "Airbnb" / "Booking.com" / "Direct" |
| Type de connectivité | Single select (`Partenaire certifié via Lodgify`, `API directe propre`, `iCal lecture seule`, `Manuel`) | Oui | "Partenaire certifié via Lodgify" |
| Fournisseur technique | Single line text | Oui | "Lodgify" |
| Statut intégration | Single select (`Actif`, `Lecture seule`, `Inactif`, `En test`) | Oui | "Actif" |
| Capacités activées | Multiple select (`Lecture réservations`, `Lecture disponibilité`, `Écriture tarifs`, `Écriture disponibilité`, `Messages`) | Oui | "Lecture réservations", "Lecture disponibilité" |
| Notes / risques | Long text | Non | "Aucune API directe possible sans certification Airbnb" |
| sys_created_at | Created time | Auto | — |

**Vues utiles** : `Canaux actifs`, `Canaux en lecture seule` (rappel visuel
des limites).

---

## Table 4 — `Listings`

**Objectif** : table de jonction Unit ↔ Channel, portant les identifiants
externes et l'état de synchronisation par annonce publiée.

| Champ | Type | Obligatoire | Exemple |
|---|---|---|---|
| Nom listing *(concat. auto)* | Formula (`Unit & " – " & Channel`) | Auto | "Appartement 2B – Airbnb" |
| Unit | Link to `Units` | Oui | — |
| Channel | Link to `Channels` | Oui | — |
| sys_external_id *(clé technique)* | Single line text | Oui | "38492017" |
| URL annonce | URL | Non | — |
| Statut sync | Single select (`Actif`, `En pause`, `Erreur`, `Non connecté`) | Oui | "Actif" |
| Mapping tarifs actif | Checkbox | Oui | true |
| Mapping disponibilité actif | Checkbox | Oui | true |
| sys_last_synced_at | Date (avec heure) | Auto (via n8n) | 2026-07-01T08:03:00Z |

**Clé métier** : `Channel + sys_external_id` (unicité applicative vérifiée par
n8n avant création).

**Vues utiles** : `En erreur`, `Non connectés` (annonces sans mapping —
alerte de couverture incomplète).

---

## Table 5 — `Reservations`

**Objectif** : cœur du système. Une réservation confirmée, quel que soit son
canal d'origine.

| Champ | Type | Obligatoire | Exemple |
|---|---|---|---|
| Référence *(clé métier lisible)* | Formula/Autonumber | Auto | "RES-000482" |
| sys_external_id | Single line text | Oui (si sync) | "HMXYZ123" |
| Channel | Link to `Channels` | Oui | "Airbnb" |
| Listing | Link to `Listings` | Oui | "Appartement 2B – Airbnb" |
| Unit (lookup via Listing) | Lookup | Auto | "Appartement 2B" |
| Guest | Link to `Guests` | Oui | "Jean Dupont" |
| Date d'arrivée | Date | Oui | 2026-08-10 |
| Date de départ | Date | Oui | 2026-08-15 |
| Nb voyageurs | Number | Oui | 3 |
| Statut réservation | Single select (`Confirmée`, `En attente`, `Annulée`, `Modifiée`, `No-show`, `Terminée`) | Oui | "Confirmée" |
| Montant total | Currency | Oui | 620.00 |
| Devise | Single select | Oui | "EUR" |
| Montant payé au propriétaire | Currency | Non | 550.00 |
| Date de réservation | Date | Oui | 2026-06-20 |
| Date d'annulation | Date | Non | — |
| Raison d'annulation | Long text | Non | — |
| Conflit détecté | Checkbox | Auto (n8n) | false |
| Cleaning Tasks (liaison) | Link to `Cleaning Tasks` | Auto | — |
| Message Log (liaison) | Link to `Message Log` | Auto | — |
| sys_sync_hash *(idempotence)* | Single line text | Oui (si sync) | "a1b2c3..." |
| sys_source | Single select (`Webhook`, `Poll`, `Manuel`) | Oui | "Poll" |
| sys_last_synced_at | Date avec heure | Auto | — |
| sys_created_at / sys_updated_at | Created/Modified time | Auto | — |

**Clé métier d'idempotence** : `Channel + sys_external_id`. Le
`sys_sync_hash` (hash du payload normalisé) sert à détecter si une mise à
jour réelle a eu lieu avant d'écrire (évite les écritures inutiles et les
faux "Updated At").

**Vues utiles** : `Arrivées du jour`, `Départs du jour`, `Confirmées à
venir`, `Conflits détectés`, `Annulées récentes`.

---

## Table 6 — `Guests`

**Objectif** : fiche voyageur, dédupliquée autant que possible.

| Champ | Type | Obligatoire | Exemple |
|---|---|---|---|
| Nom complet *(clé métier partielle)* | Single line text | Oui | "Jean Dupont" |
| Email *(clé métier principale)* | Email | Recommandé | "jean.dupont@mail.com" |
| Téléphone | Phone | Non | "+33612345678" |
| Pays | Single select | Non | "France" |
| Langue | Single select | Non | "FR" |
| Nb séjours | Rollup (count sur `Reservations`) | Auto | 3 |
| Consentement RGPD / source | Single select (`Réservation OTA`, `Formulaire direct`) | Oui | "Réservation OTA" |
| Reservations (liaison) | Link to `Reservations` | Auto | — |
| Notes | Long text | Non | — |
| sys_created_at | Created time | Auto | — |

**Clé métier de dédoublonnage** : `Email` normalisé en minuscule (à défaut,
`Nom + Téléphone`). La déduplication stricte reste un point d'attention
manuel — les OTA ne fournissent pas toujours un identifiant client stable
inter-plateforme.

**Vues utiles** : `Clients récurrents (Nb séjours > 1)`.

---

## Table 7 — `Availability`

**Objectif** : calendrier interne jour par jour et par Unit, consolidé depuis
toutes les sources (réservations, blocages manuels, iCal externe).

| Champ | Type | Obligatoire | Exemple |
|---|---|---|---|
| Clé jour-unité *(clé métier, formula)* | Formula (`Unit & "_" & DATETIME_FORMAT(Date,'YYYY-MM-DD')`) | Auto | "Appartement2B_2026-08-10" |
| Unit | Link to `Units` | Oui | — |
| Date | Date | Oui | 2026-08-10 |
| Statut | Single select (`Disponible`, `Réservé`, `Bloqué manuel`, `Bloqué iCal externe`, `Maintenance`) | Oui | "Réservé" |
| Reservation (si applicable) | Link to `Reservations` | Non | RES-000482 |
| Source du blocage | Single select (`Reservation`, `Manuel`, `iCal Airbnb`, `iCal Booking`, `Maintenance`) | Oui | "Reservation" |
| sys_last_synced_at | Date avec heure | Auto | — |

**Vues utiles** : `Aujourd'hui`, `30 prochains jours par unité`
(vue Calendar), `Blocages manuels actifs`.

**Note d'échelle** : une ligne par jour et par unité peut générer un volume
important (ex. 10 unités × 365 jours = 3 650 lignes/an). C'est un choix
assumé pour la simplicité de requêtage et de détection de conflit ; à
surveiller si le nombre d'unités dépasse ~50 (limites de lignes du plan
Airtable à vérifier selon votre abonnement).

---

## Table 8 — `Rates`

**Objectif** : tarif et restrictions par unité et par date.

| Champ | Type | Obligatoire | Exemple |
|---|---|---|---|
| Clé jour-unité *(formula)* | Formula | Auto | "Appartement2B_2026-08-10" |
| Unit | Link to `Units` | Oui | — |
| Date | Date | Oui | 2026-08-10 |
| Prix / nuit | Currency | Oui | 145.00 |
| Devise | Single select | Oui | "EUR" |
| Séjour minimum (nuits) | Number | Non | 2 |
| Séjour maximum (nuits) | Number | Non | 14 |
| Type de tarif | Single select (`Base`, `Weekend`, `Saison haute`, `Promo`) | Oui | "Saison haute" |
| Statut de propagation | Single select (`À pousser`, `Poussé`, `Erreur`, `Validé manuellement`) | Oui | "Poussé" |
| sys_last_synced_at | Date avec heure | Auto | — |

**Vues utiles** : `À pousser (Phase 3+)`, `Erreurs de propagation`.

---

## Table 9 — `Cleaning Tasks`

**Objectif** : tâches ménage générées automatiquement après un check-out (ou
manuellement pour une maintenance).

| Champ | Type | Obligatoire | Exemple |
|---|---|---|---|
| Référence *(autonumber)* | Autonumber | Auto | "CLN-000112" |
| Unit | Link to `Units` | Oui | — |
| Reservation liée | Link to `Reservations` | Non (si générée par check-out) | RES-000482 |
| Date prévue | Date | Oui | 2026-08-15 |
| Type de tâche | Single select (`Ménage standard`, `Ménage profond`, `Inspection`) | Oui | "Ménage standard" |
| Statut | Single select (`À faire`, `Assignée`, `En cours`, `Terminée`, `Bloquée`) | Oui | "À faire" |
| Prestataire | Single line text (ou Link vers table Cleaners si créée plus tard) | Non | "Marie C." |
| Durée estimée (min) | Number | Non | 90 |
| Créée automatiquement | Checkbox | Auto | true |
| sys_created_at | Created time | Auto | — |

**Vues utiles** : `À faire aujourd'hui`, `À faire cette semaine`,
`Bloquées` (alerte).

---

## Table 10 — `Message Log`

**Objectif** : trace de toute communication liée à une réservation
(uniquement les canaux réellement accessibles : email/SMS propres, ou
messages relayés par l'API Lodgify si son périmètre le permet).

| Champ | Type | Obligatoire | Exemple |
|---|---|---|---|
| Référence | Autonumber | Auto | "MSG-004821" |
| Reservation | Link to `Reservations` | Oui | RES-000482 |
| Guest (lookup) | Lookup | Auto | "Jean Dupont" |
| Direction | Single select (`Entrant`, `Sortant`) | Oui | "Sortant" |
| Canal message | Single select (`Email`, `SMS`, `Relayé Lodgify`) | Oui | "Email" |
| Type de message | Single select (`Confirmation`, `Rappel arrivée`, `Instructions accès`, `Relance avis`, `Réclamation`) | Oui | "Rappel arrivée" |
| Contenu | Long text | Oui | — |
| Statut | Single select (`Envoyé`, `Échoué`, `En attente`, `Lu`) | Oui | "Envoyé" |
| Automatique | Checkbox | Oui | true |
| Erreur | Long text | Non | — |
| sys_created_at | Created time | Auto | — |

**Vues utiles** : `Échecs récents`, `En attente d'envoi`.

---

## Table 11 — `Sync Log`

**Objectif** : journal technique de chaque exécution de synchronisation —
pièce maîtresse de la supervision et du debug.

| Champ | Type | Obligatoire | Exemple |
|---|---|---|---|
| Référence | Autonumber | Auto | "LOG-102938" |
| Workflow | Single select (liste des noms de workflows n8n) | Oui | "Sync Réservations" |
| Type entité | Single select (`Reservation`, `Availability`, `Rate`, `Listing`) | Oui | "Reservation" |
| Table cible | Single line text | Oui | "Reservations" |
| Record ID cible | Single line text | Non | "recAbC123" |
| Action | Single select (`Create`, `Update`, `Skip (doublon)`, `Delete`) | Oui | "Update" |
| Statut exécution | Single select (`Succès`, `Échec`, `Partiel`) | Oui | "Succès" |
| Payload brut (JSON) | Long text | Oui | `{...}` |
| Payload normalisé (JSON) | Long text | Non | `{...}` |
| sys_execution_id (n8n) | Single line text | Oui | "n8n-exec-88213" |
| sys_idempotency_key | Single line text | Oui | "airbnb_HMXYZ123" |
| Durée (ms) | Number | Non | 340 |
| Message erreur | Long text | Non | — |
| sys_created_at | Created time | Auto | — |

**Vues utiles** : `Échecs des dernières 24h`, `Par workflow`.

**Note de volumétrie** : cette table croît vite (potentiellement des
centaines de lignes/jour). Prévoir un workflow n8n d'archivage/purge
périodique (ex. export puis suppression des logs > 90 jours) — cf.
`docs/n8n-blueprint.md`, workflow "Logs d'exécution".

---

## Table 12 — `Errors / Alerts`

**Objectif** : vue consolidée des anomalies nécessitant une action humaine —
distincte du `Sync Log` technique, orientée traitement/résolution.

| Champ | Type | Obligatoire | Exemple |
|---|---|---|---|
| Référence | Autonumber | Auto | "ALT-00341" |
| Sévérité | Single select (`Info`, `Warning`, `Critical`) | Oui | "Critical" |
| Type d'erreur | Single select (`Conflit de réservation`, `Échec API`, `Échec authentification`, `Timeout`, `Donnée invalide`) | Oui | "Conflit de réservation" |
| Source | Single line text (nom du workflow) | Oui | "Détection de conflits" |
| Description | Long text | Oui | "Chevauchement détecté Unit Appartement 2B du 10 au 12/08" |
| Entité liée (table + ID) | Single line text | Non | "Reservations / recAbC123" |
| Statut de traitement | Single select (`Nouveau`, `En cours`, `Résolu`, `Ignoré`) | Oui | "Nouveau" |
| Assigné à | Collaborator | Non | — |
| Date de détection | Date avec heure | Auto | — |
| Date de résolution | Date avec heure | Non | — |
| Notification envoyée | Checkbox | Auto | true |
| Canal de notification | Single select (`Telegram`, `Email`) | Oui | "Telegram" |

**Vues utiles** : `Critiques non résolues` (vue par défaut à l'ouverture de
la base), `Résolues cette semaine` (revue hebdo).
